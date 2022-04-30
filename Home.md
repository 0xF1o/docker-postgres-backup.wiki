# Related Notes

## Backup and Restore of postgres containers with docker compose

### Backup complete database
```sh
docker-compose exec db pg_dumpall -U postgres --clean --if-exists > dump.sql
```

### Restore into empty instance
make sure instance is empty. remove volumes before restart maybe like so: `docker-compose down -v`
```sh
cat dump.sql | docker-compose exec -T db psql -U postgres
```