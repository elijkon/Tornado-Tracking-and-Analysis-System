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
├── 📄 HTML Web Interfaces (CGI Frontend)
│   ├── StateForm.html            # Input state geographic/demographic details
│   ├── eventForm.html            # Input new weather event categories
│   ├── ratingsForm.html          # Register storm wind speeds & ratings
│   ├── tornadoForm.html          # Form to log details of a specific tornado
│   ├── casultyStatsForm.html     # Insert injury/fatality/damage metrics
│   ├── searchForm.html           # Core search form by ID
│   ├── ratingSearch.html         # Double-parameter search by State & Rating
│   ├── deleteEvent.html          # Remove logged tornado records
│   ├── updateRatingForm.html     # Modify existing rating profiles
│   └── runQue.html               # Multi-option Analytical Dashboard trigger
│
├── ⚙️ Python Backend Scripts (CGI Handlers)
│   ├── runQue.py                 # Directs database analytics queries
│   ├── ratingSearch.py           # Handles state + rating parameter queries
│   ├── searchT.py                # Performs point queries by tornado ID
│   ├── deleteEvent.py            # Executes parameterized record deletion
│   ├── updateRatings.py          # Executes updates to rating information
│   └── updateTornados.py         # Executes updates to tornado paths
│
└── 🗃️ Database Setup & Seeders
    ├── createTornadoTables.py    # DDL script creating the 5 relational tables
    ├── sample_que.py             # CLI verification script testing the 5 core queries
    ├── insertTorAndCas.py        # Seed data with transaction-safe multi-inserts
    ├── insertManyTornados.py     # Bulk seeder for core storm logs
    ├── insertManyState.py        # Bulk geographic initialization seeder
    ├── insertRatings.py          # EF rating scale seed values
    ├── insertState.py / ...      # Singular state/casuality record generators
    ├── tornados.db               # Pre-populated SQLite Database file
    ├── tornado_er_diagram.png    # Database ER schema visualization
    └── *.xlsx                    # Original seed worksheets (state, tornado, casualties, etc.)
```

---

## 🛠️ Setup & Running Instructions

### Prerequisites
* **Python 3.11+** installed and added to your system environment variables.
* **Apache HTTP Server** (or any server capable of running CGI scripts like XAMPP or Pop!_OS Apache2).
* The SQLite driver (included out of the box with Python standard library).

### 1. Database Initialization & Seeding
To initialize the SQLite database (`tornados.db`) from scratch and populate it:

```bash
# 1. Create tables with foreign key constraints enabled
python createTornadoTables.py

# 2. Seed static geographic and rating lookup sheets
python insertManyState.py
python insertRatings.py

# 3. Seed transactional storm metrics and casualties
python insertManyTornados.py
python insertTorAndCas.py
```

### 2. Configure the CGI Pathing
1. Move the `.html` templates and `.py` scripts to your server's web directory (typically `cgi-bin` or configured virtual hosts).
2. Verify the Python executable path at the very first line of each `.py` file matches your local installation:
   ```python
   #!C:/Users/mouse/AppData/Local/Programs/Python/Python311/python.exe
   ```
3. Update the SQLite database connection path inside the Python files to point to your absolute database location:
   ```python
   sqlite3.connect("C:/Users/mouse/tornados.db")
   ```

### 3. Verify System Operations
To run a direct test of the analytical queries via the command-line interface, run:
```bash
python sample_que.py
```
This will print clean tuple outputs of your database's analytical queries directly to your console!
