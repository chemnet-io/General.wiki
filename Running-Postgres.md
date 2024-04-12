# Running Postgres


To run postgres pull the following image:

```
docker pull ankane/pgvector
```

Run it with the following command, the password will be set to dinobbio123:

```
docker run --name dinobbio-postgres -e POSTGRES_PASSWORD=dinobbio123 --restart=unless-stopped -d ankane/pgvector
```