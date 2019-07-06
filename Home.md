Notes for replacement deduplication:

MardiaDB which can scale to over 1billion rows (currently over 1 billion rows in redis - requiring in excess of 256GB of RAM!).

Expiration based on date with a reaper.

Process:

Login to IA
Get the current items
Load items from local DB into memory
Check items against memory for ones which are already "indexed"
Start download pool (threaded)
Download pool - Checks for a CDX in https://archive.org/download/item/ if exists, aquire it, import into db
Add item id to iaitem table.

Reaper:
Runs every x minutes (5?) and then reaps items with a date older than 30 days from the db.

DB:

items: columns (sha1, url, date, hash)
iaitems: columns(id, item)