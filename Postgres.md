# Running Postgres


To run Postgres pull the following image:

```
docker pull ankane/pgvector
```

Run it with the following command. The password will be set to `dinobbio123`:

```
docker run --name dinobbio-postgres -e POSTGRES_PASSWORD=dinobbio123 --restart=unless-stopped -d ankane/pgvector
```