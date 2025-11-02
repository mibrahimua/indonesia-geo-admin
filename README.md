# 🇮🇩 Indonesia Geo Admin

**Indonesia Geo Admin** is a comprehensive geospatial dataset containing the **administrative boundaries** of Indonesia’s provinces (`ADM1`) and cities/regencies (`ADM2`), enriched with official **Kemendagri codes** and standardized names.

This dataset is designed for **PostGIS**, **geospatial analysis**, and **location-based services**, providing high-accuracy polygon and multipolygon geometry data aligned with official administrative divisions.

---

## 🧭 Features

- ✅ Province (`ADM1`) and City/Regency (`ADM2`) boundaries  
- ✅ Geometry data stored as **Polygon / MultiPolygon (EPSG:4326)**  
- ✅ Official **Kemendagri codes** for administrative reference  
- ✅ Standardized province and city naming (uppercase, Bahasa Indonesia)  
- ✅ Import scripts and DDL for PostgreSQL/PostGIS  
- ✅ Sample queries for spatial lookup (find province/city by coordinate)

---

## 🗺️ Data Structure

### 1️⃣ Province Table (`indonesia_province`)
| Column | Type | Description |
|---------|------|-------------|
| `id` | `bigint` | Primary key |
| `code` | `varchar(30)` | Kemendagri province code |
| `name` | `varchar(255)` | Province name in Bahasa Indonesia |
| `iso_code` | `varchar(50)` | ISO code (e.g. `ID-JT`) |
| `level` | `varchar(50)` | Administrative level (ADM1) |
| `geom_json` | `text` | Raw GeoJSON geometry |
| `geom` | `geometry(MultiPolygon, 4326)` | Spatial geometry |

### 2️⃣ City Table (`indonesia_city`)
| Column | Type | Description |
|---------|------|-------------|
| `id` | `bigint` | Primary key |
| `code` | `varchar(30)` | Kemendagri city/regency code |
| `name` | `varchar(255)` | Official formatted name (e.g. `KAB. ACEH BARAT`, `KOTA SEMARANG`) |
| `province_code` | `varchar(10)` | Derived from the first 2 digits of the code |
| `level` | `varchar(50)` | Administrative level (ADM2) |
| `geom_json` | `text` | Raw GeoJSON geometry |
| `geom` | `geometry(MultiPolygon, 4326)` | Spatial geometry |

---

## ⚙️ Installation & Setup

### 1️⃣ Requirements
- PostgreSQL 13+  
- PostGIS extension  
- Python 3.10+ (optional for import script)
- `geopandas`, `psycopg2`, and `shapely` if using Python import

Install PostGIS:
```sql
CREATE EXTENSION postgis;
