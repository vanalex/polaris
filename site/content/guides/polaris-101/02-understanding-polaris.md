---
#
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
#
linkTitle: "2. Understanding Polaris"
title: "Polaris 101, Chapter 2: Understanding Polaris"
description: "Realms, catalogs, namespaces and tables, the metastore, and how credential vending keeps storage access secure."
weight: 2
tags:
  - learning-path
  - beginner
---

**Part 1: Foundations** · Concept · About 15 minutes

[Chapter 1](/guides/polaris-101/01-catalog-fundamentals/) ended with Apache Polaris as the
catalog that Spark and Trino share. This chapter looks inside it: how Polaris organizes what it
manages, where it keeps that information, and what happens when an engine asks for the
`sales.orders` table. As in Chapter 1, there are no commands to run.

## The big picture

A Polaris deployment has three parts to keep in mind:

```text
  Query engines          CLI, Console, scripts
  (Spark, Trino, ...)             │
         │ Iceberg REST API       │ Management API
         ▼                        ▼
  ┌──────────────────────────────────────────────┐
  │                Polaris server                │
  └──────────────────────────────────────────────┘
         │                        │
         ▼                        ▼
  Metastore                Object storage
  catalogs, namespaces,    Iceberg metadata files,
  tables, principals,      manifests, data files
  roles, grants
```

- **The Polaris server** answers every request. Engines use the Iceberg REST API to work with
  namespaces, tables and views. Administrators use the Management API to create catalogs,
  principals and roles.
- **The metastore** is the database where Polaris keeps its own records.
- **Object storage** holds the tables themselves. Polaris reads and writes Iceberg metadata files
  there, but the data files travel directly between the engine and the storage.

## How Polaris organizes things

Everything in Polaris has a place in one hierarchy:

```text
  Realm: POLARIS
  ├── Catalog: analytics            ──► s3://bucket/
  │   ├── Namespace: sales
  │   │   ├── Table: orders
  │   │   └── Table: customers
  │   └── Namespace: marketing
  │       └── Namespace: campaigns
  │           └── Table: clicks
  └── Principals and principal roles
```

### Realms

A **realm** is the outermost boundary. It has its own catalogs, principals and roles, and nothing
in one realm is visible from another. That lets a single deployment serve separate tenants, or
keep staging apart from production.

Each request belongs to exactly one realm. With the default configuration, a client selects it
with the `Polaris-Realm` HTTP header, and a request without the header goes to the default realm,
`POLARIS`. If you only need one realm, you can mostly forget that realms exist.

### Catalogs

A **catalog** is what an engine connects to. In Spark or Trino, you give it a name and point it at
Polaris. Each catalog has a **storage configuration**, which says where its tables may live and
how Polaris gets access to that location, for example an S3 bucket and the IAM role to use.

There are two types. Polaris itself manages the tables of an **internal** catalog. An **external**
catalog represents one that is managed by another system. This learning path only uses internal
catalogs.

### Namespaces and tables

**Namespaces** group tables inside a catalog, and they can be nested: `marketing.campaigns` is a
namespace inside `marketing`. **Tables** and **views** live in a namespace. From an engine, you
usually address a table by its full path, such as `analytics.sales.orders`.

### Principals and roles

A **principal** is an identity, such as a person or a Spark job. Principals don't receive
privileges directly. They get them through roles, which is covered in Chapter 5.

## The metastore: what Polaris remembers

Chapter 1 described a catalog as something that maps a table name to its current metadata file.
The **metastore** is where Polaris stores that mapping, together with the rest of the hierarchy
above: catalogs, namespaces, principals, roles and grants.

The split between the metastore and object storage is worth remembering:

| Question | Where the answer lives |
|---|---|
| Does `sales.orders` exist, and which metadata file is current? | Metastore |
| Who can read it? | Metastore, with Polaris's built-in access control |
| What are its columns, partitions and snapshots? | Metadata file in object storage |
| What are its rows? | Data files in object storage |

Polaris supports several databases as a metastore, including PostgreSQL. There's also an in-memory
option for trying things out. It loses everything when the server stops: the table files are still
in the bucket, but Polaris no longer knows about them.

{{< alert note "Metastore or Hive Metastore?" >}}
In Polaris, "metastore" means the database behind the Polaris server. It isn't the Hive Metastore,
which is a separate catalog service. Engines never connect to the Polaris metastore directly.
{{< /alert >}}

## Credential vending: access without shared keys

An engine has to read files from object storage. The simple solution is to give each engine a
long-lived key to the bucket, but that key works for every table in it, whatever the catalog's
access rules say. If the key leaks, so does everything else in the bucket.

With **credential vending**, only Polaris has lasting access to the storage. When an engine loads a
table, Polaris can hand it temporary credentials that are limited in three ways:

- **Where:** they cover the location of that table, not the whole bucket.
- **What:** they allow reading only, or reading and writing, depending on the principal's
  privileges.
- **How long:** they expire, and an engine that needs more time has to ask Polaris again.

The mechanism depends on the storage. On Amazon S3, for example, Polaris asks the AWS Security
Token Service (STS) for a temporary session. Azure and Google Cloud Storage have their own
equivalents.

Expiry has a flip side. If you revoke a principal's access, Polaris refuses its next request, but
credentials that were already handed out can keep working until they expire.

## Putting it together: loading a table

Suppose a Trino user runs `SELECT * FROM analytics.sales.orders`, and Trino is set up to use vended
credentials:

```text
  Trino                      Polaris                 Metastore / Storage
    │  1. load sales.orders     │                             │
    │ ────────────────────────► │                             │
    │                           │  2. check privileges        │
    │                           │  3. find metadata file ───► │ metastore
    │                           │     and read it ──────────► │ object storage
    │                           │  4. get temporary           │
    │                           │     credentials ──────────► │ storage provider
    │  5. table metadata        │                             │
    │     + credentials         │                             │
    │ ◄──────────────────────── │                             │
    │  6. read manifests and data files                       │
    │ ──────────────────────────────────────────────────────► │ object storage
```

1. Trino asks Polaris to load the table. The request carries a token that identifies the
   principal.
2. Polaris checks that the principal is allowed to read the table.
3. It looks up the current metadata file in the metastore and reads that file from storage.
4. It obtains temporary credentials for the table's location, or reuses cached ones that are still
   valid.
5. It returns the table metadata and the credentials in one response.
6. Trino reads the manifests and data files directly from object storage. The rows never pass
   through Polaris.

A write starts the same way. The engine writes new data files and manifests to storage, then sends
a commit to Polaris. Polaris writes the new metadata file and moves the pointer in the metastore,
but only if the table hasn't changed in the meantime. This is the atomic step from Chapter 1.

## Recap

- A realm contains catalogs, a catalog contains namespaces, and a namespace contains tables, views
  and other namespaces.
- The metastore holds what Polaris knows: the hierarchy, the access rules and the pointer to each
  table's current metadata file. The tables themselves stay in object storage.
- Credential vending gives an engine short-lived access to one table, so it doesn't need its own
  key to the bucket.
- Polaris handles metadata and access. Data files move directly between the engine and storage.

## Learn more

- [Realms](/releases/latest/realm/)
- [Polaris entities](/releases/latest/entities/)
- [Metastores](/releases/latest/metastores/)
- [Vended credentials reference](/releases/latest/vended-credentials/)
- [Access control](/releases/latest/managing-security/access-control/)

## Next

Chapter 3, **Getting started**, starts the local environment, so you can see these parts running.
It isn't published yet. Until it is, go back to the
[Polaris 101 overview](/guides/polaris-101/) and try the Quickstart exercise.
