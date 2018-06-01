    sudo docker run -d --name timescaledb_01 -p 5432:5432 timescale/timescaledb-postgis:latest-pg10
    sudo docker exec -it timescaledb_01 psql -U postgres

Inside postgres prompt:

    create database balanceit_db;
    create role bi_api with password 'Qwerty@123';
    alter role "bi_api" with login;
    alter database balanceit_db owner to bi_api;
    \c balanceit_db;    
    create schema cloud;
    set search_path to public,cloud;
    

