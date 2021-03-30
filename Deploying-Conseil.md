# Cryptonomic's Deployment
The following diagram is a description of how we've deployed Conseil

![Host table](https://drive.google.com/file/d/1ok7oLU74hlqAdaVc4eEUMRLdBDaR6laX/preview)

# Restoring from a DB Dump
The following steps should be taken to restore a Conseil instance from a previously taken database dump.

1. Stop and nuke everything:  `docker-compose --env-file=./<env_file> down -v`
1. Download dump in `/opt/conseil-dumps`: `cd /opt/conseil-dumps && wget <conseil_dump_url>`
1. Start postgres: `docker-compose --env-file=<env_file> up -d conseil-postgres`
1. Break into container: `docker exec -ti <container_name> /bin/sh`
1. Connect to psql: `psql -U captain -d conseil-mainnet -W` 
1. List tables: `SELECT * FROM pg_catalog.pg_tables;`
1. Restore dump (after verifying tables and exiting psql): `pg_restore -U captain -c -d conseil-mainnet /opt/conseil-dumps/<conseil_dump_file>`