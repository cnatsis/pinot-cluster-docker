# Apache Pinot cluster using Docker

Create an Apache Pinot cluster using `Docker` and `docker compose`.

The cluster runs [Apache Pinot 1.6.0](https://github.com/apache/pinot/releases/tag/release-1.6.0) and consists of:

| Component  | Instances | Host ports                     |
|------------|-----------|--------------------------------|
| ZooKeeper  | 3         | 2181, 2182, 2183               |
| Controller | 2         | 9001, 9002                     |
| Broker     | 2         | 7001, 7002                     |
| Server     | 2         | 8001/8011, 8002/8012 (admin)   |

## Table of contents

- [Apache Pinot cluster using Docker](#apache-pinot-cluster-using-docker)
  - [Table of contents](#table-of-contents)
  - [Requirements](#requirements)
  - [Run](#run)
  - [Ingest sample data](#ingest-sample-data)
  - [Query data](#query-data)
  - [Tear down](#tear-down)
  - [References](#references)

## Requirements

- Docker with Docker Compose v2 (`docker compose`)
- About 10 GB of memory available to Docker. Each Pinot component's JVM heap is capped through `JAVA_OPTS` in `docker-compose.yml`.

## Run

Deploy the cluster using the command:

```bash
docker compose up -d --wait
```

`--wait` blocks until every container reports healthy, which takes about 3 minutes.
Then open the Apache Pinot controller UI at [http://localhost:9001](http://localhost:9001).

## Ingest sample data

The repository contains everything needed to load the `tracks.csv` dataset (semicolon-delimited):

| File                        | Purpose                                              |
|-----------------------------|------------------------------------------------------|
| `tracks.csv`                | Sample data                                          |
| `tracks-schema.json`        | Pinot schema                                         |
| `tracks-table-offline.json` | Offline table config, replicated to both servers     |
| `tracks_job_spec.yml`       | Batch ingestion job spec (CSV reader with `;` delimiter) |

Run the following commands:

```bash
# Create temp folders in the container
docker exec pinot-controller-1-1 mkdir -p /tmp/raw_data/tracks
docker exec pinot-controller-1-1 mkdir -p /tmp/definitions/

# Copy files to container
docker cp tracks.csv pinot-controller-1-1:/tmp/raw_data/tracks/
docker cp tracks-schema.json pinot-controller-1-1:/tmp/definitions/
docker cp tracks-table-offline.json pinot-controller-1-1:/tmp/definitions/
docker cp tracks_job_spec.yml pinot-controller-1-1:/tmp/definitions/

# Add schema and table
docker exec -it pinot-controller-1-1 \
    /opt/pinot/bin/pinot-admin.sh AddTable \
    -controllerPort 9001 \
    -schemaFile /tmp/definitions/tracks-schema.json \
    -tableConfigFile /tmp/definitions/tracks-table-offline.json \
    -exec

# Ingest CSV data
docker exec -it pinot-controller-1-1 \
    /opt/pinot/bin/pinot-admin.sh LaunchDataIngestionJob \
    -jobSpecFile /tmp/definitions/tracks_job_spec.yml
```

## Query data

Query the `tracks` table from the controller's **Query Console**, or send a query to either broker:

```bash
curl -s -X POST http://localhost:7001/query/sql \
    -H 'Content-Type: application/json' \
    -d '{"sql": "SELECT artist, COUNT(*) AS tracks FROM tracks GROUP BY artist ORDER BY tracks DESC LIMIT 5"}'
```

## Tear down

```bash
docker compose down        # stop the cluster, keep data
docker compose down -v     # stop the cluster and delete all data volumes
```

## References

- [Personal Blog](https://cnatsis.com)
- [Apache Pinot Documentation](https://docs.pinot.apache.org/)
- [StarTree](https://www.startree.ai/)
