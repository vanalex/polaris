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
linkTitle: "3. Getting started"
title: "Polaris 101, Chapter 3: Getting started"
description: "Start the shared local environment, check that every service is healthy, and find your credentials."
weight: 3
tags:
  - learning-path
  - beginner
---

**Part 2: Your first table** · Hands-on · About 10 minutes, plus the first download

[Chapter 2](/guides/polaris-101/02-understanding-polaris/) described the parts of a Polaris
deployment. In this chapter you start all of them on your machine, sign in to Apache Polaris and
look at what a brand-new realm contains. Every later chapter uses the same environment.

## Concept: the local environment

One Docker Compose file starts everything you need:

| Service | Role in Chapter 2 | Where to find it |
|---|---|---|
| `polaris` | The Polaris server | API: `localhost:8181`, health: `localhost:8182` |
| `postgres` | The metastore | Only inside the environment |
| `rustfs` | Object storage, compatible with Amazon S3 | Console: [localhost:9001](http://localhost:9001) |
| `spark`, `trino` | The query engines, used in Chapter 6 | Trino: [localhost:8080](http://localhost:8080) |

Two more services do one job and exit. `polaris-bootstrap` creates the realm `POLARIS` and its
first principal, and `bucket-setup` creates a bucket named `polaris-101`.

The storage keys are only given to `polaris`. Spark and Trino don't have any, so they depend on the
credentials that Polaris vends.

## Exercise: start the environment

You need Docker with Docker Compose v2, `curl` and [jq](https://jqlang.org/download/). The first
start downloads about 3 GB of images. Give Docker at least 4 GB of memory.

If the [Quickstart](/guides/quickstart/) is still running, stop it first, because it uses the same
ports:

```bash
docker compose -p polaris-quickstart down
```

### 1. Get the Compose file

Create a folder for the learning path and download the file into it:

```bash
mkdir polaris-101 && cd polaris-101
curl --fail -O https://raw.githubusercontent.com/apache/polaris/refs/heads/main/site/content/guides/polaris-101/docker-compose.yml
```

Run all the commands in the hands-on chapters from this folder.

<!-- Guide testing: use the Compose file from the source tree instead of downloading it.
```shell
cd "$SITE_TEST_GUIDE_DIR"
```
-->

### 2. Start the services

```shell
docker compose up -d --wait
```

The command returns when every service is ready. You can run it again at any time: services that are
already running are left alone.

### 3. Check that everything is healthy

```shell
docker compose ps
```

You should see five running services: `polaris`, `postgres`, `rustfs`, `spark` and `trino`. All
except `spark`, which has no health check, are marked `healthy`.

Polaris also reports its own health, including its connection to the metastore:

```shell
curl -s http://localhost:8182/q/health | jq -r .status
```

The answer should be `UP`.

### 4. Sign in to Polaris

A new realm has a single principal, the administrator. In this environment, its credentials are:

- **Client ID:** `root`
- **Client secret:** `s3cr3t`

Exchange them for an access token, which later requests use to identify you:

```shell
export TOKEN=$(curl -s http://localhost:8181/api/catalog/v1/oauth/tokens \
  --user root:s3cr3t \
  -d grant_type=client_credentials \
  -d scope=PRINCIPAL_ROLE:ALL | jq -r .access_token)
```

`scope=PRINCIPAL_ROLE:ALL` asks for all the roles that the principal has. The token expires after
an hour. If a request returns `401 Unauthorized`, run this command again.

Now ask Polaris for its catalogs:

```shell
curl -s http://localhost:8181/api/management/v1/catalogs \
  -H "Authorization: Bearer $TOKEN" | jq .
```

On a new environment, the list is empty. You create the first catalog in Chapter 4.

{{< alert warning "Local use only" >}}
These credentials are public, and `root` can administer the whole realm. In a real deployment, choose
a strong secret and give each person and engine its own principal. That's covered in Chapter 5.
{{< /alert >}}

## Under the hood

You made two kinds of request:

| Request | What it does |
|---|---|
| `POST /api/catalog/v1/oauth/tokens` | Iceberg REST API: exchanges the client ID and secret for a token |
| `GET /api/management/v1/catalogs` | Management API: lists the catalogs in the realm |

Neither one named a realm, so Polaris used the default, `POLARIS`.

Chapter 2 said that the metastore holds everything Polaris knows. You can see that for yourself by
asking PostgreSQL what `polaris-bootstrap` created:

```shell
docker compose exec -T postgres psql -U postgres -d POLARIS \
  -c "SELECT realm_id, name FROM polaris_schema.entities ORDER BY id"
```

The result includes the principal `root` and a principal role named `service_admin`, which makes
`root` an administrator. The other entry, `root_container`, is the internal parent of everything
else in the realm. These tables are internal to Polaris, so it's fine to look, but always make
changes through the APIs.

## Checkpoint

Ask Polaris who can sign in:

```shell
curl -s http://localhost:8181/api/management/v1/principals \
  -H "Authorization: Bearer $TOKEN" | jq -r '.principals[].name'
```

The answer should include `root`. If it does, the server, the metastore and your token all work.

<!-- Guide testing: verify what the chapter says the reader sees.
```shell
test "$(curl -s http://localhost:8182/q/health | jq -r .status)" = "UP"
test "$(docker compose ps --services --status running | sort | xargs)" = "polaris postgres rustfs spark trino"
test "$(curl -s http://localhost:8181/api/management/v1/catalogs -H "Authorization: Bearer $TOKEN" | jq '.catalogs | length')" = "0"
test "$(curl -s http://localhost:8181/api/management/v1/principals -H "Authorization: Bearer $TOKEN" | jq -r '.principals[].name')" = "root"
```
-->

## Stop and resume

To take a break, stop the services:

```shell
docker compose stop
```

To pick up where you left off, start them again from the same folder, then get a new token as in
step 4:

```shell
docker compose up -d --wait
```

<!-- Guide testing: the realm and its credentials survive a restart.
```shell
curl -s http://localhost:8181/api/catalog/v1/oauth/tokens --user root:s3cr3t -d grant_type=client_credentials -d scope=PRINCIPAL_ROLE:ALL | jq -e .access_token > /dev/null
```
-->

Your catalogs and tables are kept in Docker volumes, so they also survive `docker compose down`. To
delete everything and start the learning path from scratch, remove the volumes too:

```bash
docker compose down --volumes
```

## If something goes wrong

- **A port is already in use:** another program uses 8080, 8181, 8182 or 9001. Stop it, then run
  `docker compose up -d --wait` again.
- **A service doesn't become healthy:** read its log, for example with
  `docker compose logs polaris`. If a container was stopped for lack of memory, give Docker more.

## Recap

- One command starts Polaris, its metastore, object storage and two query engines.
- Bootstrapping creates a realm with one administrator, `root`, and no catalogs.
- Clients exchange a client ID and secret for a token, and send that token with every request.
- What you create is kept until you delete the volumes.

## Learn more

- [Admin Tool: bootstrapping realms](/releases/latest/admin-tool/)
- [Relational JDBC metastore](/releases/latest/metastores/relational-jdbc/)
- [Using the Polaris REST APIs with curl](/guides/rest-api/)

## Next

Chapter 4, **Working with Polaris**, creates a catalog, a namespace and your first Iceberg table. It
isn't published yet. Until it is, you can explore the REST APIs with the
[curl guide](/guides/rest-api/). It uses the same ports, so stop this environment first.
