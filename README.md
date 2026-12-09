# YallaDrop — Local Business Delivery & Fulfillment Management System (Team 78 — Milestone 3)

Full-stack web application for **GUC Databases I (Winter 2026) — Milestone 3**, built with Node.js, Express, and Microsoft SQL Server. All operations call the official Milestone 2 stored procedures, functions, and views, complemented by Team 78's helper script `Team_78.sql`.

## Setup & Running Instructions

### 1. Database Setup (SQL Server)
1. Run the official Milestone 2 database script provided on CMS, followed by `seed_data.sql`.
2. Select that database in SSMS (or pass `-d <DatabaseName>` to `sqlcmd -C`) and run **`Team_78.sql`** to create Team 78's helper views, functions, and interactive procedures. *(Note: `server.js` also auto-syncs `Team_78.sql` on startup.)*

### 2. Environment Configuration
Copy `.env.example` to `.env` and match your SQL Server connection settings (supports both Windows Authentication via ODBC Driver 18 and SQL Server `sa` Authentication; automatically detects `LocalDeliveryMarketplace_Team_78` or `LocalDeliveryMarketplace_Team_00`).

### 3. Install & Launch
- **Windows One-Click:** Double-click `Start_YallaDrop.bat` (creates `.env` from `.env.example` if missing, syncs `Team_78.sql`, installs npm packages if needed, starts the server, and opens `http://localhost:3000`).
- **Terminal:**
  ```powershell
  npm.cmd install
  npm.cmd start
  ```
Then open **http://localhost:3000** in your browser.

## Seed Accounts (`seed_data.sql`)
- **Super Admin:** `mona.hassan` / `Pass@001`
- **Zone Admins:** `karim.adel` / `Pass@002` (Maadi) | `hana.samir` / `Pass@003` (Zamalek)
- **Customers:** `ahmed.salem` / `Pass@017` | `sara.mostafa` / `Pass@018` | `omar.khaled` / `Pass@019` | `nour.tamer` / `Pass@022` | `youssef.amin` / `Pass@021` *(Blacklisted)*
- **Partners:** `tarek.fouad` / `Pass@004` *(Active)* | `dina.fathy` / `Pass@008` *(Pending)* | `rania.ezz` / `Pass@009` *(Suspended)* | `nabil.fares` / `Pass@024` *(Rejected)* | `mai.lotfy` / `Pass@011` *(No Business)*
- **Riders:** `ali.ibrahim` / `Pass@012` | `mostafa.kamal` / `Pass@013` | `yehia.saad` / `Pass@014` *(Offline)* | `ziad.nabil` / `Pass@015` | `fady.ramzy` / `Pass@016`

## Automated End-to-End API Verification
While the server is running (`npm.cmd start`), run in a second terminal:
```powershell
npm.cmd test
```
