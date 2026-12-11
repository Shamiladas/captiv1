# CAPTIV – DATA DICTIONARY

**Version:** 1.0  
**Purpose:** Defines the tables, columns, data types and constraints for the Captiv Business Management System.

## 1. Region

| Column | Type | Constraint | Description |
|---|---|---|---|
| region_id | INT | PK, Auto Increment | Unique region identifier |
| region_name | VARCHAR(100) | NOT NULL, UNIQUE | Name of the region |

## 2. Country

| Column | Type | Constraint | Description |
|---|---|---|---|
| country_id | INT | PK, Auto Increment | Unique country identifier |
| country_name | VARCHAR(100) | NOT NULL | Country name |
| region_id | INT | FK, NOT NULL | References Region |

## 3. Sector

| Column | Type | Constraint | Description |
|---|---|---|---|
| sector_id | INT | PK, Auto Increment | Unique sector identifier |
| sector_name | VARCHAR(100) | NOT NULL, UNIQUE | Industry or business sector name |

## 4. Client

| Column | Type | Constraint | Description |
|---|---|---|---|
| client_id | INT | PK, Auto Increment | Unique client identifier |
| client_name | VARCHAR(150) | NOT NULL | Client organisation name |
| country_id | INT | FK, NOT NULL | References Country |
| email | VARCHAR(150) | NULL allowed | Client contact email |
| phone | VARCHAR(30) | NULL allowed | Client contact number |
| created_at | TIMESTAMP | NULL allowed | Date and time the record was created |

## 5. Engine

| Column | Type | Constraint | Description |
|---|---|---|---|
| engine_id | INT | PK, Auto Increment | Unique engine identifier |
| engine_name | VARCHAR(100) | NOT NULL, UNIQUE | Name of the Captiv business engine |
| description | TEXT | NULL allowed | Description of the engine |

## 6. Engagement

| Column | Type | Constraint | Description |
|---|---|---|---|
| engagement_id | INT | PK, Auto Increment | Unique engagement identifier |
| client_id | INT | FK, NOT NULL | References Client |
| engagement_name | VARCHAR(150) | NOT NULL | Name of the project or engagement |
| description | TEXT | NULL allowed | Engagement details |
| start_date | DATE | NULL allowed | Engagement start date |
| end_date | DATE | NULL allowed | Engagement end date |
| status | VARCHAR(30) | NOT NULL | Current engagement status |

## 7. Engineer

| Column | Type | Constraint | Description |
|---|---|---|---|
| engineer_id | INT | PK, Auto Increment | Unique engineer identifier |
| engineer_name | VARCHAR(150) | NOT NULL | Engineer's name |
| email | VARCHAR(150) | NOT NULL, UNIQUE | Engineer's email |
| job_title | VARCHAR(100) | NULL allowed | Engineer's job title |
| is_active | BOOLEAN | NOT NULL | Indicates whether the engineer is active |

## 8. Metric

| Column | Type | Constraint | Description |
|---|---|---|---|
| metric_id | INT | PK, Auto Increment | Unique metric identifier |
| engagement_id | INT | FK, NOT NULL | References Engagement |
| metric_name | VARCHAR(100) | NOT NULL | Name of the performance metric |
| metric_value | DECIMAL(12,2) | NULL allowed | Recorded metric value |
| recorded_at | TIMESTAMP | NULL allowed | Date and time the metric was recorded |

## 9. Incident

| Column | Type | Constraint | Description |
|---|---|---|---|
| incident_id | INT | PK, Auto Increment | Unique incident identifier |
| engagement_id | INT | FK, NOT NULL | References Engagement |
| incident_title | VARCHAR(150) | NOT NULL | Short incident title |
| description | TEXT | NULL allowed | Details of the incident |
| severity | VARCHAR(20) | NULL allowed | Incident severity |
| status | VARCHAR(30) | NULL allowed | Current incident status |
| reported_at | TIMESTAMP | NULL allowed | Date and time the incident was reported |

## 10. ClientSector

| Column | Type | Constraint | Description |
|---|---|---|---|
| client_id | INT | PK, FK | References Client |
| sector_id | INT | PK, FK | References Sector |

The combination of client_id and sector_id forms a composite primary key. It connects clients to their business sectors.

## 11. EngagementEngine

| Column | Type | Constraint | Description |
|---|---|---|---|
| engagement_id | INT | PK, FK | References Engagement |
| engine_id | INT | PK, FK | References Engine |

The combination of engagement_id and engine_id forms a composite primary key. It records which engines are used in an engagement.

## 12. EngagementEngineer

| Column | Type | Constraint | Description |
|---|---|---|---|
| engagement_id | INT | PK, FK | References Engagement |
| engineer_id | INT | PK, FK | References Engineer |
| assigned_at | TIMESTAMP | NULL allowed | Date and time the engineer was assigned |

The combination of engagement_id and engineer_id forms a composite primary key. It records which engineers work on each engagement.

---

**Note:** This is the initial database design (ERD v1). Data types and constraints may be refined during implementation.