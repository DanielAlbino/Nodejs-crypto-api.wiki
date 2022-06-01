# Postgres

This project is using the following tables:

     - users
     - spread
     - blacklist

<br>

## users Table

The user table is used to store all the necessary information from the user such as the name, username, password and to verify if that user has admin privileges or not.

Structure

| id  | name      | username   | password  | isAdmin |
|-----|-----------|------------|-----------|---------|


Query

```sql
CREATE TABLE users(
    id serial primary key,
    name TEXT NOT NULL,
    username TEXT NOT NULL,
    password TEXT NOT NULL,
    isAdmin BOOLEAN NOT NULL
)
```
<br>

## spread Table
The spread table will store the spread conditions. When we create the table by default we are going to insert a firt value for the spread.

Structure

| id  | spread |
|-----|--------|

Query

```sql
CREATE TABLE spread(
    id serial primary key,
    spread DOUBLE PRECISION
)

INSERT INTO spread(spread) VALUES(0)
```

<br>

## blacklist Table
The blacklist table will store all the tokens that are expired or the user logged out.

Structure

| id  | token  |
|-----|--------|

Query

```sql
CREATE TABLE blacklist(
    id serial primary key,
    token TEXT NOT NULL
)
```



