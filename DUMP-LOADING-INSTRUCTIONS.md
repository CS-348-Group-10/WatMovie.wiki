# Production Database Setup

## Download the Database Dump

Download the latest production database dump from the following link:

[Production DB Dump](https://github.com/CS-348-Group-10/WatMovie/releases/download/1.0.0/production.sql.gz)

## Overview

If you are using **Docker**, skip to the [Docker Setup](#docker-setup) section.

## Local Database Setup

Ensure you have PostgreSQL installed and running. Then, use the following credentials to load the dump:

```
USER=watmovieuser
NAME=watmovie
PASSWORD=watmovie
```

### Steps to Load the Dump Locally

1. Extract the dump file:
   ```sh
   gunzip production.sql.gz
   ```
2. Create the database (if not already created):
   ```sh
   createdb -U watmovieuser watmovie
   ```
3. Import the dump into PostgreSQL:
   ```sh
   psql -U watmovieuser -d watmovie -f production.sql
   ```

## Docker Setup

If you are using Docker to run PostgreSQL, follow these steps:

1. Start a PostgreSQL container:
   ```sh
   docker run --shm-size=2g --name watmovie-prod -e POSTGRES_USER=watmovieuser -e POSTGRES_PASSWORD=watmovie -e POSTGRES_DB=watmovie -p 5432:5432 -d postgres -c shared_buffers=2GB -c work_mem=32MB
   ```
2. Copy the zipped dump file into the container:
   ```sh
   docker cp production.sql.gz watmovie-prod:/production.sql.gz
   ```
3. Unzip the dump file inside the container:
   ```sh
   docker exec -i watmovie-prod gunzip /production.sql.gz
   ```
4. Load the dump inside the running container:
   ```sh
   docker exec -i watmovie-prod psql -U watmovieuser -d watmovie -f /production.sql
   ```

Your production database should now be successfully loaded and ready to use!