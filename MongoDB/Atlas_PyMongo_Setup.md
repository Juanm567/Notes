# MongoDB Atlas + PyMongo — setup recap

[← Home](../README.md) · [Quick cheat sheet](CHEATSHEET.md) · [Scrapy notes](../Web_Scraping/Scrappy_MongoDB.md)

**Session:** December 24, 2026 · **OS:** Windows / PowerShell

## Goal

Connect Python to a cloud-hosted MongoDB database for a Scrapy project. Atlas hosts the database, so no local MongoDB server is needed.

```text
Scrapy → item pipeline → PyMongo → Atlas cluster → books_db → books
```

## 1. Set up Atlas

1. Create an Atlas project and a free cloud cluster.
2. Create a database user under Database Access. This is separate from your Atlas website account.
3. Add your current public IP to the project's IP access list.
4. Verify the cluster and connect with the database username.

In PowerShell:

```powershell
atlas clusters list
atlas dbusers list
atlas accessLists list
atlas clusters connect CLUSTER_NAME --connectWith mongosh --username DB_USERNAME
```

Replace `CLUSTER_NAME` and `DB_USERNAME` with the actual values. Enter your database password when prompted.

Inside `mongosh`:

```javascript
use books_db
db.createCollection("books")
show collections
exit
```

## 2. Install Python dependencies

With the project's virtual environment active:

```powershell
python -m pip install pymongo python-dotenv
```

In Atlas, open the cluster's **Connect → Drivers and Client Libraries → Python → PyMongo (Synchronous)** and copy the connection URI.

## 3. Store the connection URI

Create a `.env` file in the project root, outside the virtual environment.

```dotenv
MongoURI="mongodb+srv://DB_USERNAME:ENCODED_PASSWORD@CLUSTER_HOST/"
```

Use the URI provided by Atlas, replacing the password placeholder. URL-encode special characters in credentials when needed. The URI is data, not a PowerShell command.

Add these entries to `.gitignore` before committing code:

```gitignore
.env
.venv/
venv/
__pycache__/
```

## 4. Verify the Python connection

Create `database.py` beside `.env`:

```python
import os
from dotenv import load_dotenv
from pymongo import MongoClient

load_dotenv()

with MongoClient(os.environ["MongoURI"], serverSelectionTimeoutMS=10000) as client:
    print(client.admin.command("ping"))
```

Run:

```powershell
python database.py
```

Expected result: `{'ok': 1.0}`. This confirms communication with the cluster. Actual write access depends on the database user's role.

## 5. Adapt the Scrapy tutorial

The tutorial uses a local URI. In the Scrapy project's `settings.py`, use the Atlas URI from the environment instead:

```python
import os
from dotenv import load_dotenv

load_dotenv()

MONGO_URI = os.environ["MongoURI"]
MONGO_DATABASE = "books_db"
```

The pipeline can use these settings with `MongoClient` just as it would for a local database. Keep `MongoURI` (the environment variable) distinct from `MONGO_URI` (the Scrapy setting).

See the [Real Python tutorial](https://realpython.com/web-scraping-with-scrapy-and-mongodb/#store-the-scraped-data-in-mongodb) for the next steps.

## Troubleshooting recap

| Problem | Fix |
| :--- | :--- |
| CLI lists no clusters | Check the selected project and whether the cluster actually exists. |
| CLI cannot detect public IP | Add your current public IP manually in Network Access. Never open access to every IP just to fix a connection. |
| Database user already exists | Reuse it; verify roles with `atlas dbusers list`. |
| Collection creation unauthorized | Reconnect with the correct database username and verify a role such as `readWrite` on the target DB. Project administration is not database administration. |
| URI not recognized as a command | Put it in `.env`, not directly into PowerShell. |
| `KeyError: 'MongoURI'` | Match the variable name exactly and call `load_dotenv()` first. |
| Cryptography warning | A successful ping confirmed the connection; the exact warning was not diagnosed. Investigate if it persists or becomes an exception. |

## Progress

- [x] Atlas cloud cluster configured
- [x] Shell authenticated and collection created
- [x] Python ping returned successfully
- [ ] Finish Scrapy pipeline
- [ ] Run the spider and verify stored documents
- [ ] Handle duplicates

## References

- [Atlas connection prerequisites](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
- [Atlas CLI connect command](https://www.mongodb.com/docs/atlas/cli/current/command/atlas-clusters-connect/)
- [PyMongo connection guide](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/connect/)
