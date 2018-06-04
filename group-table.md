Schema for creating groups in SQL Database

    create table if not exists cloud.groups(id bigserial,
                                            group_id text primary key not null,
                                            group_admin text not null,
                                            group_members jsonb  not null,
                                            group_name text);
                                            