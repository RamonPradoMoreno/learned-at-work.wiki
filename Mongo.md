## Useful commands
1. Kill server:
   ```bash
   mongo admin --eval "db.shutdownServer()"
   ```
2. Create db:
   ```bash
   use hola
   ```
3. Add document to db:
   ```bash
   db.movie.insert({"name":"tutorials point"})
   ```
4. Dump all databases, with users and in only one file:
   ```bash
   mongodump --gzip --archive=/tmp/shared/dump.gz
   ```
5. Restore all databases from previous dump:
   ```bash
   mongorestore --gzip --archive=/tmp/dump.gz
   ```