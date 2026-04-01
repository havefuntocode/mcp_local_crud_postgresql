# CRUD PostgreSQL MCP Server Erfahrungsbericht
Ziel war es hier einen MCP-Server als Brücke zwischen dem Claude-Client und einer PostgreSQL-Datenbank zu entwickeln, um CRUD Answeisungen auszuführen. 
Hierbei handelt es sich um einen kleinen Erfahrungsbericht. Hier ging es mir also in erster Linie darum Erkenntnisse zu gewinnen und zu lernen.
Der Quellkode für den MCP-Server wurde von Claude erstellt. 


## Voraussetzungen

- Python 3.11+
- PostgreSQL
- Claude Desktop (Windows)
- Bibliotheken: mcp, pscopg2-binary

## Bibliotheken in Python bereit stellen

```bash
pip install fastmcp psycopg2-binary
```

## Datenbankstruktur
Die Datenbank die für den Erhfahrungsbericht verwendet wurde, habe ich mit folgenden drei Anweisungen eingerichtet.
```sql

CREATE DATABASE mitarbeiter_db
    ENCODING 'UTF8'
    LC_COLLATE 'de_DE.UTF-8'
    LC_CTYPE   'de_DE.UTF-8'
    TEMPLATE   template0;

    
CREATE TABLE employees (
    id         SERIAL PRIMARY KEY,
    first_name VARCHAR(100),
    last_name  VARCHAR(100),
    department VARCHAR(100),
    salary     NUMERIC(10,2),
    hire_date  DATE
);

INSERT INTO employees (first_name, last_name, department, salary, hire_date) VALUES
    ('Anna',    'Müller',    'Engineering',  72000.00, '2021-03-15'),
    ('Ben',     'Schmidt',   'Marketing',    58000.00, '2020-07-01'),
    ('Clara',   'Weber',     'Engineering',  81000.00, '2019-11-20'),
    ('David',   'Fischer',   'HR',           54000.00, '2022-01-10'),
    ('Eva',     'Becker',    'Marketing',    62000.00, '2021-09-05'),
    ('Frank',   'Hoffmann',  'Engineering',  91000.00, '2018-04-22'),
    ('Greta',   'Schulz',    'HR',           51000.00, '2023-06-01'),
    ('Hans',    'Wagner',    'Sales',        67000.00, '2020-02-14');

```

## Claude Desktop Konfiguration

Die Datei `claude_desktop_config.json` `(C:\Users\user\AppData\Roaming\Claude\claude_desktop_config.json)` wurde um folgenden Eintrag ergänzt:

```json
"crud-postgresql": {
  "command": "c:/Users/<user>/AppData/Local/Programs/Python/Python311/python.exe",
  "args": ["c:/deploy/mcp/crud_postgresql/server.py"],
  "env": {
    "host":     "localhost",
    "user":     "postgres",
    "password": "dein-passwort",
    "database": "mitarbeiter_db",
    "port":     "5432"
  }
}
```

## Verfuegbare Tools

| Tool | Beschreibung |
|------|-------------|
| `get_employees` | Alle Mitarbeiter abrufen, optional nach Abteilung filtern |
| `get_departments` | Alle Abteilungen abrufen |
| `add_employee` | Neuen Mitarbeiter hinzufuegen |
| `update_employee` | Mitarbeiter aktualisieren (nur geaenderte Felder) |
| `delete_employee` | Mitarbeiter loeschen |

## Wichtige Hinweise fuer Windows

In `postgresql.conf` muss folgendes gesetzt sein:

```
lc_messages = 'en_US.UTF-8'
```

Sonst kommt es zu einem `UnicodeDecodeError` beim Verbindungsaufbau mit psycopg2.
