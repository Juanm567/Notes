# MongoDB cheat sheet

[← Home](../README.md) · [Atlas + PyMongo setup](Atlas_PyMongo_Setup.md)

**Last updated:** December 24, 2026

## Tools — what and when

| Tool | What it does | When to use |
| :--- | :--- | :--- |
| Atlas | Cloud-hosted MongoDB | Store data remotely |
| Atlas CLI (`atlas`) | Manages cloud resources | Clusters, database users, IP access |
| MongoDB Shell (`mongosh`) | Interactive database terminal | Query and modify documents directly |
| Compass | GUI for MongoDB | Inspect documents and indexes visually |
| PyMongo | Python database driver | Connect scripts, Scrapy or backends |
| Database Tools | Backup and transfer utilities | Import/export, dump/restore |
| Community Server | Local database engine | Develop locally or offline |
| Terraform provider | Infrastructure as code | Reproduce and manage cloud environments |

## Data hierarchy

```text
Cluster → Database → Collection → Document → Field
```

MongoDB stores BSON documents (similar to JSON). Collections group related documents.

## Atlas CLI — run in PowerShell

| Command | When to use |
| :--- | :--- |
| `atlas clusters list` | See clusters in your project |
| `atlas projects list` | Find project IDs |
| `atlas config list` | List CLI profiles |
| `atlas config describe PROFILE` | Check the selected profile |
| `atlas dbusers list` | Check database users and roles |
| `atlas accessLists list` | Check allowed IPs |
| `atlas accessLists create --currentIp` | Allow your current public IP |
| `atlas clusters connect CLUSTER --connectWith mongosh --username USER` | Open shell with a specific database user |

Replace uppercase placeholders with your own values.

## Enter MongoDB Shell — run in PowerShell

**MongoDB Atlas (cloud):**

```powershell
mongosh "mongodb+srv://CLUSTER_HOST/" --username USER
```

Get the exact command from Atlas → Connect → Shell. Replace `CLUSTER_HOST` and `USER` with your cluster hostname and database username. Enter your password when prompted.

**Local MongoDB (server must be running):**

```powershell
mongosh
```

**Alternative using Atlas CLI:**

```powershell
atlas clusters connect CLUSTER --connectWith mongosh --username USER
```

If PowerShell cannot find `mongosh`, install MongoDB Shell and add it to PATH. Once connected, run `show dbs` to list databases or `exit` to return to PowerShell.

### Find your Atlas cluster hostname in PowerShell

```powershell
# List cluster names
atlas clusters list

# View full cluster details (default output may only show a summary)
atlas clusters describe CLUSTER --output json

# Extract only the SRV connection URI
(atlas clusters describe CLUSTER --output json | ConvertFrom-Json).connectionStrings.standardSrv
```

Replace `CLUSTER` with your cluster name. Example output: `mongodb+srv://cluster0.abc123.mongodb.net`. The hostname is `cluster0.abc123.mongodb.net`, not just `cluster0`. Use the returned URI directly with `mongosh` and `--username USER`. Atlas → Connect → Shell also provides the full command.

## MongoDB Shell — run at the `mongosh` prompt

| Command | When to use |
| :--- | :--- |
| `show dbs` | List databases you can access |
| `use books_db` | Switch to a database |
| `db` | Check the current database |
| `show collections` | List its collections |
| `db.createCollection("books")` | Explicitly create a collection |
| `db.books.find()` | Read documents |
| `db.books.countDocuments({})` | Count documents |
| `db.runCommand({ping: 1})` | Test connectivity |
| `db.runCommand({connectionStatus: 1})` | Check authenticated users and roles |
| `exit` | Return to PowerShell |

## PyMongo — Python

```python
import os
from dotenv import load_dotenv
from pymongo import MongoClient

load_dotenv()
client = MongoClient(os.environ["MongoURI"])
db = client["books_db"]
books = db["books"]

print(client.admin.command("ping"))
```

| Method | When to use |
| :--- | :--- |
| `MongoClient(uri)` | Create a client for your server or cluster |
| `client["database"]` | Reference a database |
| `db["collection"]` | Reference a collection |
| `client.admin.command("ping")` | Verify the connection |
| `books.find_one(filter)` | Retrieve a matching document |
| `books.find(filter)` | Retrieve a cursor over matching documents |
| `books.count_documents({})` | Count documents |
| `client.close()` | Release connections when finished |

Use synchronous PyMongo for straightforward scripts; async PyMongo for workloads already using asynchronous I/O. Selecting a database or collection does not create it on the server until a write or explicit creation.

## Database Tools — run in PowerShell

| Tool | When to use |
| :--- | :--- |
| `mongoimport` | Import JSON or CSV |
| `mongoexport` | Export JSON or CSV |
| `mongodump` | Back up database data in BSON |
| `mongorestore` | Restore a BSON backup |

## Remember

- **Atlas login ≠ database login.** Use database credentials to connect to data.
- **Atlas CLI ≠ mongosh.** One controls infrastructure; the other queries data.
- **`.venv` ≠ `.env`.** One isolates Python dependencies; the other holds configuration.
- Keep actual credentials out of Git; use limited database permissions and restrict allowed IPs.
- Prefer a reusable client in an application; close it at shutdown.

[Official MongoDB documentation](https://www.mongodb.com/docs/) · [Atlas CLI reference](https://www.mongodb.com/docs/atlas/cli/current/) · [PyMongo reference](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)
