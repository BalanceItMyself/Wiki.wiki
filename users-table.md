Base schema for user table in database

    create table cloud.users(id bigserial,
                  user_id text primary key,
                  user_name text not null,
                  user_mail text not null,
                  user_age int,
                  user_sex text,
                  user_occupatiom text
                  );