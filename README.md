# 🌪️ Tornado Tracking and Analysis System

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![Apache CGI](https://img.shields.io/badge/Apache-CGI-D22128?style=for-the-badge&logo=apache&logoColor=white)](#)

A full-stack, transactional web system designed for logging, querying, and analyzing historical tornado data. Driven by a robust relational SQLite database and a Python CGI backend, the system offers both web-based interactive dashboards for CRUD operations and advanced multi-dimensional statistical queries (such as regional damage tallies and wind speed comparisons).

---

## 🗺️ Database Architecture

The system features a **3rd Normal Form (3NF)** relational database designed to guarantee data integrity and support complex joins across geography, event meteorology, storm strength ratings, and casualty metrics.

### Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    State ||--o{ Tornado : "records"
    Rating ||--o{ Tornado : "classifies"
    EventType ||--o{ Tornado : "categorizes"
    Tornado ||--|| CasualtyStats : "measures"

    State {
        int StateID PK
        string Name
        string Abbreviation
        string Region
        int Population
        float AreaSqMi
    }

    Rating {
        int RatingID PK
        string Code "e.g., EF-0 to EF-5"
        string Description
        int MinWindSpeed
        int MaxWindSpeed
        string DamageLevel
    }

    EventType {
        int EventTypeID PK
        string Name
        string Description
        string LandOrWater
        int FrequencyRank
        string ExampleRegion
    }

    Tornado {
        int TornadoID PK
        int StateID FK
        int RatingID FK
        int EventTypeID FK
        string StartTime
        float PathLengthMi
    }

    CasualtyStats {
        int StatID PK
        int TornadoID FK
        int Injuries
        int Fatalities
        float PropertyDamage
        float CropDamage
    }
```

---

## ⚡ Key Features

### 🖥️ 1. Dynamic CGI Web Forms (CRUD Operations)
Includes beautifully structured, native HTML templates connecting directly to Python CGI transaction scripts:
* **Insertion Form:** Insert state boundaries, rating models, new storm events, and corresponding casualties sequentially.
* **Deletion Dashboard:** Remove invalid tornado events safely without breaking relational integrity.
* **Update Panel:** Dynamically update wind rating specifications, wind bands, and storm paths.
* **Targeted Search:** Query tornado properties by specific unique IDs or cross-reference rating systems instantly.

### 📊 2. Built-in Multi-Dimensional Analytics
The analytical engine (`runQue.py` & `sample_que.py`) provides instant execution of complex analytical reports:
1. **Casualties Dashboard:** Aggregates and filters tornado events resulting in fatalities.
2. **Economic Damage Rankings:** Finds the single most destructive tornado based on total property damage.
3. **State frequency metrics:** Group and rank states by overall tornado volume.
4. **Meteorological statistics:** Calculate average path length (miles) grouped by EF ratings.
5. **Regional analysis:** Pinpoint storms active within specific US regions (e.g., *Midwest*).

---

## 📁 Repository Structure

```bash
├── 📁 cgi-bin/                   # Python CGI Backend scripts (Transaction handlers)
│   ├── deleteEvent.py            # Executes parameterized record deletion
│   ├── insertCasultyStats.py     # Inserts casualty & cost metrics
│   ├── insertEvent.py            # Registers new weather event types
│   ├── insertRatings.py          # CGI handler for EF wind speed ratings
│   ├── insertState.py            # CGI handler for state geographic information
│   ├── insertTornado.py          # CGI handler to log new tornado occurrence details
│   ├── ratingSearch.py           # Handles dual-parameter State + EF Rating searches
│   ├── runQue.py                 # Core multi-option dynamic Analytics Dashboard query runner
│   ├── searchT.py                # Performs single-parameter point queries by Tornado ID
│   └── updateRatings.py          # Modifies storm rating classification profiles
│
├── 📁 public/                    # Static Web Frontend Assets (DocumentRoot)
│   ├── index.html                # [NEW] Beautiful, modern Centralized Landing Dashboard
│   ├── StateForm.html            # Interface to log state demographic & geographic data
│   ├── casultyStatsForm.html     # Interface to log casualty, injury, & damage statistics
│   ├── deleteEvent.html          # Panel to safely delete registered storm records
│   ├── eventForm.html            # Interface to record new wind/storm event categories
│   ├── ratingSearch.html         # Double-parameter search interface (State & Rating)
│   ├── ratingsForm.html          # Interface to register wind scale configurations
│   ├── runQue.html               # Multi-option Analytical Dashboard trigger
│   ├── searchForm.html           # Simple targeted search by Tornado ID
│   ├── tornadoForm.html          # Form to input touchdown log details
│   └── updateRatingForm.html     # Dashboard to update wind speed classification specs
│
├── 📁 database/                  # SQLite Database & administrative CLI tools
│   ├── tornados.db               # Fully-seeded relational SQLite Database file
│   ├── createTornadoTables.py    # DDL schema initialization script
│   ├── sample_que.py             # CLI analytical query verification script
│   ├── updateTornados.py         # CLI batch manual correction utility script
│   │
│   └── 📁 seeds/                 # Raw Excel sheets & programmatic database seeders
│       ├── casualtystats.xlsx    # Raw dataset for casualties & economic damages
│       ├── eventtype.xlsx        # Raw lookup dataset for weather event types
│       ├── rating.xlsx           # Raw wind band scale reference sheet
│       ├── state.xlsx            # Raw geographic & census metrics sheet
│       ├── tornado.xlsx          # Raw historic storm occurrence database logs
│       ├── insertManyCasultyStats.py # Bulk seeder for casualty metrics
│       ├── insertManyState.py    # Bulk seeder for geographic boundaries
│       ├── insertManyTornados.py # Bulk seeder for tornado touchdowns
│       └── insertTorAndCas.py    # Combined transaction-safe storm & casualty seeder
│
├── 📁 docs/                      # Technical Documentation & schemas
│   ├── Tornado_Data_Dictionary.docx  # Multi-table field description & type mapping
│   └── tornado_er_diagram.png    # Database ER schema visualization
│
├── .gitignore                    # Local caching and temporary system filters
└── README.md                     # Project documentation overview
```

---

## 🛠️ Setup & Running Instructions

### Prerequisites
* **Python 3.11+** installed and added to your system environment variables.
* **Apache HTTP Server** (or any server capable of running CGI scripts like XAMPP or Pop!_OS Apache2).
* The SQLite driver (included out of the box with Python standard library).

### 1. Database Initialization & Seeding
To initialize the SQLite database (`database/tornados.db`) from scratch and populate it:

```bash
# 1. Create tables with foreign key constraints enabled
python database/createTornadoTables.py

# 2. Seed static geographic and lookup tables
python database/seeds/insertManyState.py

# 3. Seed transactional storm metrics and casualties
python database/seeds/insertManyTornados.py
python database/seeds/insertTorAndCas.py
```

### 2. Configure the CGI Pathing
1. Move the contents of the `public/` directory to your web server's DocumentRoot (or virtual host directory).
2. Move the contents of the `cgi-bin/` directory to your web server's designated executable `cgi-bin/` directory.
3. Verify the Python executable path at the very first line of each `.py` file inside `cgi-bin/` matches your local installation:
   ```python
   #!C:/Users/mouse/AppData/Local/Programs/Python/Python311/python.exe
   ```
4. Update the SQLite database connection path inside the Python files inside `cgi-bin/` to point to your absolute database location:
   ```python
   sqlite3.connect("C:/Users/mouse/projects2026/Tornado-Tracking-and-Analysis-System/database/tornados.db")
   ```

### 3. Verify System Operations
To run a direct test of the analytical queries via the command-line interface, run:
```bash
python database/sample_que.py
```
This will print clean tuple outputs of your database's analytical queries directly to your console!

