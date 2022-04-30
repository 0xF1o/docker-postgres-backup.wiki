# Related Notes

## Backup and Restore with docker compose

### Backup complete database
```sh
docker-compose exec db pg_dumpall -U postgres --clean --if-exists > dump.sql
```

### Restore into empty instance
make sure instance is empty. remove volumes maybe like so: `docker-compose down -v`
```sh
cat dump.sql | docker-compose exec -T db psql -U postgres
```