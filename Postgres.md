# Running Postgres


To run Postgres pull the following image:

```
docker pull ankane/pgvector
```

Run it with the following command. The password will be set to `dinobbio123` and the data will be placed on `./pg_data`:
* apparently port `5432` is already in use.

```
docker run --name dinobbio-postgres -e POSTGRES_PASSWORD=dinobbio123 -p 5433:5432 -v ./pg_data:/var/lib/postgresql/data --restart=unless-stopped -d pgvector/pgvector:pg16
```