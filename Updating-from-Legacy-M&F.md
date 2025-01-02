Broadly speaking, follow the intructions to install the game, then run the following commands from your root M&F directory (which contains `sql/update-db.sql`).

```bash
dropdb maf # Drop modern database
createdb -O maf maf # Create blank database
psql -d <db> -va -f <backup-file>.sql # Import legacy database
psql -d <db> -f sql/update-db-v3.sql # Alter 3 tables manually
php bin/console doc:sch:upd --complete --force # 638 queries expected.
php bin/console maf:database:update A1 # Command to update in-game data for new mechanics
```

If everything works as expected, you should be able to login to the game and should see a notice on your character page that you're using a legacy password.