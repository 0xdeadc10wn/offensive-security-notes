# Database and Cache Service Enumeration

## Objective

Identify exposed data services, determine whether authentication is required, and understand what databases, tables, keys or cache statistics are visible with the current level of access.

A reachable database port does not automatically mean unauthenticated access. Do not brute-force credentials; use lab-provided or discovered credentials and stay within the assessment rules.

## Ports

| Port | Service | Client |
|---:|---|---|
| 3306 | MySQL / MariaDB | `mysql` |
| 5432 | PostgreSQL | `psql` |
| 6379 | Redis | `redis-cli` |
| 11211 | Memcached | `nc` or a memcached client |
| 27017 | MongoDB | `mongosh` |

## 1. Service detection

```bash
# Identify common database/cache services.
nmap -Pn -sV -sC -p3306,5432,6379,11211,27017 __TARGET_IP__

# Run selected Nmap scripts for database information where supported.
nmap -Pn -p3306 --script mysql-info __TARGET_IP__
nmap -Pn -p5432 --script pgsql-info __TARGET_IP__
nmap -Pn -p6379 --script redis-info __TARGET_IP__
nmap -Pn -p11211 --script memcached-info __TARGET_IP__
nmap -Pn -p27017 --script mongodb-info __TARGET_IP__
```

Check the installed script names with `nmap --script-help <script-name>`; availability can vary by Nmap version.

## 2. MySQL / MariaDB (3306)

```bash
# Connect using a known lab account; -p prompts for the password.
mysql -h __TARGET_IP__ -P 3306 -u __DB_USER__ -p
```

SQL commands inside the client:

```sql
SELECT VERSION();
SHOW DATABASES;
SELECT USER();
SELECT CURRENT_USER();
```

For a database you are authorised to inspect:

```sql
USE __DATABASE_NAME__;
SHOW TABLES;
```

## 3. PostgreSQL (5432)

```bash
# Connect using a known database role; -W prompts for a password.
psql -h __TARGET_IP__ -p 5432 -U __DB_USER__ -W
```

Useful psql meta-commands:

```text
\conninfo
\l
\du
\c __DATABASE_NAME__
\dt
\q
```

`\l` lists databases, `\du` lists roles, `\dt` lists tables in the current database, and `\q` exits.

## 4. Redis (6379)

```bash
# Connect to Redis.
redis-cli -h __TARGET_IP__ -p 6379

# Test whether the server responds.
redis-cli -h __TARGET_IP__ -p 6379 PING

# Request server information where permitted.
redis-cli -h __TARGET_IP__ -p 6379 INFO

# Check the number of keys in the currently selected database.
redis-cli -h __TARGET_IP__ -p 6379 DBSIZE
```

If authentication is required, use the credentials supplied by the lab. Redis ACLs and configuration vary by version. Do not change server configuration or write files merely to test access.

## 5. Memcached (11211)

Memcached commonly speaks a simple text protocol. Read-only stats can reveal version and runtime information:

```bash
# Request service statistics from a reachable Memcached instance.
printf 'stats\r\nquit\r\n' | nc -nv __TARGET_IP__ 11211
```

Look for version, uptime, connection counts and memory statistics. Whether cache items can be read depends on the protocol, server configuration and access available.

## 6. MongoDB (27017)

```bash
# Connect to MongoDB without assuming anonymous access is enabled.
mongosh 'mongodb://__TARGET_IP__:27017'
```

Useful commands inside mongosh:

```javascript
db.adminCommand({ ping: 1 })
show dbs
use __DATABASE_NAME__
show collections
```

If authentication is required, use the correct username, password and authentication database provided by the lab. A successful connection does not guarantee permission to list every database.

## Command breakdown

- `-h`: target database host for MySQL/PostgreSQL clients.
- `-P`: MySQL TCP port; uppercase P.
- `-p`: MySQL password prompt option; lowercase p.
- `-U`: PostgreSQL role name.
- `-W`: prompt for PostgreSQL password.
- `redis-cli`: Redis command-line client.
- `PING`: basic Redis responsiveness check.
- `INFO`: reads server and subsystem information when permitted.
- `DBSIZE`: returns the key count in the selected Redis database.
- `stats`: Memcached text-protocol statistics request.
- `mongosh`: MongoDB shell client.

## What to look for

- Product version and authentication requirements.
- Database names, roles and permissions.
- Application connection strings or configuration files discovered elsewhere.
- Backups, exports or tables containing in-scope application data.
- Redis keys or cache data exposed to the current identity.
- Whether the database account has read-only or administrative privileges.

## Common problems

- **Connection refused:** service may be bound to localhost or filtered by a firewall.
- **Access denied:** service reachable, but the credentials or permissions are insufficient.
- **Client not installed:** use an available compatible client or Nmap service detection; do not assume the service is vulnerable.
- **TLS required:** connect using the client’s TLS options rather than sending credentials over plaintext.
- **Empty listing:** the account may be restricted, or the database may be empty.

## OSCP notes

Prioritise authentication checks, exposed metadata and application configuration. Database access may reveal credentials or useful application data, but it is not automatically an operating-system shell.

## References

- [Redis CLI documentation](https://redis.io/docs/latest/develop/tools/cli/)
- [Redis security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [PostgreSQL psql](https://www.postgresql.org/docs/current/app-psql.html)
- [MySQL client documentation](https://dev.mysql.com/doc/refman/8.4/en/mysql.html)
- [MongoDB mongosh](https://www.mongodb.com/docs/mongodb-shell/)
