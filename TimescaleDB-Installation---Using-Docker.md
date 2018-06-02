    sudo docker run -d --name timescaledb_01 -p 5432:5432 timescale/timescaledb-postgis:latest-pg10
    sudo docker exec -it timescaledb_01 psql -U postgres

Inside postgres prompt:

    create database balanceit_db;
    create role vijay with password 'Qwerty@123';
    alter role "vijay" with login;
    alter database balanceit_db owner to vijay;
    \c balanceit_db;    
    create schema cloud;
    set search_path to public,cloud;
    grant all privileges on all tables in schema public to vijay;
    grant all privileges on all tables in schema cloud to vijay;
    

