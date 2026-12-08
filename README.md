# docker-postgres

Docker images for Postgres SQL

## Setup

To build the image

```.sh
docker build --no-cache --progress=plain -t effectivesecurity/postgres19:main .
```

## Creating a database at launch

You can create a postgresql superuser at launch by specifying `POSTGRES_USER` and `POSTGRES_PASSWORD` variables. You may also create a database by using `POSTGRES_DB`.

```.sh
docker run --name postgresql19 -d \
-e 'POSTGRES_USER=username' \
-e 'POSTGRES_PASSWORD=postgres' \
-e 'POSTGRES_DB=my_database' \
effectivesecurity/postgres19:main
```

To connect to your database with your newly created user:

```.sh
psql -U username -h $(docker inspect --format {{.NetworkSettings.IPAddress}} postgresql19)
```
