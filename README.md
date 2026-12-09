<h1 align="center">Online Store Orders Management System</h1>

<p align="center">
  <strong>A C++17 order-management backend with a React dashboard and six custom data structures.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-18324D?style=for-the-badge" alt="C++17" />
  <img src="https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Storage-CSV-0B756F?style=for-the-badge" alt="CSV persistence" />
  <img src="https://img.shields.io/badge/DSA-6_custom_structures-0B756F?style=for-the-badge" alt="Six custom data structures" />
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#data-structures">Data Structures</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="docs/API.md">API Reference</a>
</p>

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Dashboard showing order totals, status distribution and sales charts" width="100%" />
</p>

## Overview

Manage orders from creation to delivery through a local web interface. Search by order ID, process the Pending queue, undo supported actions, inspect the audit history and plan delivery trips between Pakistani cities.

The C++ `Store` owns the business rules and CSV persistence. The React frontend communicates with it through a localhost HTTP API. A console application uses the same Store implementation.

Built as a **Data Structures and Algorithms semester project** for the BS Artificial Intelligence program at **Riphah International University**.

## Features

| Feature | What the system does |
| --- | --- |
| Order management | Create, search, filter, update, cancel and delete orders |
| Processing queue | Process Pending orders in FIFO order |
| Undo | Restore supported status actions and the original queue position |
| Activity history | Display a chronological timeline, filters and per-order history |
| Delivery planning | Calculate the fastest route, detour costs and exact stop ordering |
| Trip management | Assign Processing orders, complete trips and cancel Planned trips |
| DSA visualizations | Show tree structure, queue state and search node-visit comparisons |
| "How CSV becomes orders" view | On the Orders page: a diagram of the real load/save flow, a bounded preview of the actual runtime `orders.csv`, and a per-order inspector (parsed fields, linked-list position, queue membership, BST membership). Read-only; status changes still go through the normal controls |

## Screenshots

These screenshots come from the Windows demonstration documented in the finalized report. They show different moments in the session, so order, trip and log counts can differ.

### Order management

![Orders page filtered to five Pending orders](docs/screenshots/orders.png)

<details>
<summary><strong>"How CSV becomes orders" view (added after the finalized report)</strong></summary>

The Orders page panel shows the real load/save flow, a bounded preview of the actual runtime `orders.csv` (first 10 data rows, read fresh from disk by `GET /api/orders/csv-preview`), and one order's parsed fields with its linked-list, queue and BST roles. Changing a status through the normal table controls refreshes the preview, so the saved row change is visible in the file text. This capture was taken on a Linux VM against an isolated copy of the sample data; it is not part of the Windows session in the finalized report.

![How CSV becomes orders panel: flow diagram, live orders.csv preview with the just-changed row highlighted, and the order inspector](docs/screenshots/csv-to-orders.png)

</details>

<details>
<summary><strong>Order details and delivery history</strong></summary>

Order #1016 after explicit trip completion, with assignment and completion entries retained in its history.

![Order details and recorded delivery history](docs/screenshots/order-history.png)

</details>

<details>
<summary><strong>FIFO processing queue</strong></summary>

![FIFO queue with order 1006 at the front and marked NEXT](docs/screenshots/processing-queue.png)

</details>

### Delivery planning

Production route: **Lahore to Karachi, 900 minutes and 1,210 km**. The objective is minimum travel time. Distance describes the selected route.

![Delivery Planner with the production Lahore to Karachi route](docs/screenshots/delivery-planner.png)

<details>
<summary><strong>Detour cost comparison</strong></summary>

Via Faisalabad: **930 minutes and 1,230 km**, adding **30 minutes and 20 km** to the direct Karachi route.

![Faisalabad detour with its additional time and distance](docs/screenshots/detour.png)

</details>

<details>
<summary><strong>Intermediate-city matching with the separate test graph</strong></summary>

The test dataset removes the Lahore-Islamabad direct road. Dijkstra then selects **Lahore, Rawalpindi, Islamabad**, taking **275 minutes and 315 km**. Orders #1005 and #1021 match Rawalpindi. Production roads remain unchanged, and the frontend disables trip creation in test mode.

![Test graph route through Rawalpindi](docs/screenshots/intermediate-route.png)

![Eligible Rawalpindi orders 1005 and 1021](docs/screenshots/eligible-orders.png)

</details>

<details>
<summary><strong>Delivery trips</strong></summary>

Only Processing orders may be assigned to a trip. Assignment marks them Shipped. Explicit completion marks them Delivered. Cancelling a Planned trip releases its orders back to Processing.

![Trips page showing one Planned trip and one Completed trip](docs/screenshots/trips.png)

</details>

<details>
<summary><strong>Activity Log BST</strong></summary>

The tree uses `(timestamp, logId)` as its key. Inorder traversal gives chronological history. The screenshot shows a tree excerpt, including its right-leaning shape.

![Activity timeline and an excerpt of the Activity Log BST](docs/screenshots/activity-logs.png)

</details>

### Linked List vs BST benchmark

On the clean 30-order dataset, the same **1,000 searches** visit **16,400 nodes** in the Linked List and **4,600 nodes** in the Order BST. These are node visits, rather than elapsed-time measurements.

![DSA Performance page with Linked List and BST node-visit totals](docs/screenshots/dsa-performance.png)

## Data Structures

| Custom structure | Source | Role and complexity |
| --- | --- | --- |
| Linked List | [`backend/include/dsa/LinkedList.h`](backend/include/dsa/LinkedList.h) | Stores all orders. Append O(1) with a tail pointer. Search and deletion by ID O(n). |
| Queue | [`backend/include/dsa/OrderQueue.h`](backend/include/dsa/OrderQueue.h) | Pending orders in FIFO order. Enqueue and dequeue O(1). Removal or restoration at a specific position can take O(n). |
| Stack | [`backend/include/dsa/ActionStack.h`](backend/include/dsa/ActionStack.h) | Supported undo actions in LIFO order. Push and pop O(1). |
| Order BST | [`backend/include/dsa/OrderBST.h`](backend/include/dsa/OrderBST.h) | Order-ID index. Lookup O(h), where h is height. O(log n) for a balanced shape, O(n) worst case. |
| Activity Log BST | [`backend/include/dsa/ActivityLog.h`](backend/include/dsa/ActivityLog.h) | Chronological index. Timeline and log-ID search O(n). Insertion includes an O(n) duplicate-ID scan. |
| Weighted Graph | [`backend/include/dsa/DeliveryGraph.h`](backend/include/dsa/DeliveryGraph.h) | Cities and roads with travel time and distance. Dijkstra uses an O(V²) vertex scan. |

The Order BST loads IDs middle-first. It does **not** rebalance after later insertions. The Activity Log BST can become skewed as timestamps arrive in order.

These costs describe structure operations. Complete application actions also perform validation, update other structures and save CSV state.

### Routing examples

| Route from Lahore | Time | Distance | Dataset |
| --- | --- | --- | --- |
| Karachi, direct | 900 min | 1,210 km | Production |
| Karachi via Faisalabad | 930 min | 1,230 km | Production |
| Karachi via Faisalabad then Multan | 960 min | 1,240 km | Production |
| Islamabad via Rawalpindi | 275 min | 315 km | Separate test graph |

[`backend/include/services/Delivery.h`](backend/include/services/Delivery.h) evaluates every permutation of requested stops and selects the least total travel time. The exact method accepts at most six stops. Route values come from the supplied project CSVs, rather than live traffic or mapping services.

## Architecture

```mermaid
flowchart TD
    UI["React and TypeScript frontend"] --> API["C++ HTTP API: server.cpp"]
    API --> STORE["Store: business rules and custom DSA"]
    CONSOLE["Console application: main.cpp"] --> STORE
    STORE --> CSV["CSV persistence: orders, roads, trips and logs"]
```

| Component | Technology |
| --- | --- |
| Backend | C++17, cpp-httplib, nlohmann/json |
| Frontend | React 19, TypeScript, Vite 6, Tailwind CSS 4 |
| Visualization | Recharts and React Flow |
| Persistence | `data/sample/orders.csv`, `data/sample/delivery_routes.csv`, `delivery_trips.csv`, `activity_logs.csv` |
| Testing | C++ regression suite, shell API integration checks and Vitest |

The API binds to **127.0.0.1:8080**. CORS permits the frontend at `http://localhost:5173` and `http://127.0.0.1:5173`. The standalone Python `archive/legacy-python/app.py` is a legacy demonstration GUI, separate from the React/C++ application.

## Getting Started

### Requirements

- A C++17 compiler, such as MinGW-w64 g++ on Windows (including `mingw32-make`)
- CMake 3.20 or newer
- Node.js 22 or newer with npm
- Git Bash and Python 3 for the optional API integration script

### 1. Clone the repository

```powershell
git clone https://github.com/AbdulrafayAwan-72427/Online-Store-Orders-Management-System.git
cd Online-Store-Orders-Management-System
```

### 2. Build and start the backend

From the project root, in Windows PowerShell (MinGW-w64):

```powershell
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
.\build\bin\server.exe 8080 .\data\runtime
```

On Linux:

```bash
cmake -S . -B build
cmake --build build
./build/bin/server 8080 ./data/runtime
```

CMake seeds missing runtime CSVs from `data/sample/` and `data/test/`. Existing runtime files are preserved. On a fresh checkout, the sample dataset has **30 orders, 5 Pending orders, 0 trips and 0 log entries**, with **#1006** first in the queue. Application writes go to the ignored `data/runtime/` directory.

### 3. Start the frontend

In a second terminal, from the project root:

```powershell
cd frontend
npm ci --include=dev --include=optional
npm run dev
```

Open **[http://localhost:5173](http://localhost:5173)**. Keep both servers running.

### 4. Console application (optional)

The console uses its current directory for CSV files. From the project root:

```powershell
Push-Location .\data\runtime
& ..\..\build\bin\store.exe
Pop-Location
```

On Linux: `(cd data/runtime && ../../build/bin/store)`.

### Windows dependency troubleshooting

If Vite reports `Cannot find module '../lightningcss.win32-x64-msvc.node'`, reinstall the frontend dependencies with the optional platform packages included. Keep the lockfile:

```powershell
cd frontend
npm ci --include=dev --include=optional
node -e "require('lightningcss'); console.log('Lightning CSS loaded successfully')"
npm run dev
```

If npm reports a blocked esbuild install script, review the package named in that message before approving its script. Dependency audit findings require separate review. A forced audit fix may change major dependency versions.

## Testing

### Commands

C++ regression suite, after building, from the project root:

```powershell
ctest --test-dir build --output-on-failure
```

CTest runs all 347 checks against isolated copies under `build/test-data/`. It does not use your live runtime files.

API integration checks, from the project root using Git Bash:

```bash
bash backend/tests/test_api.sh
```

The script uses sample fixtures and `build/bin/server` (or `server.exe`), with a separate temporary data directory. An optional first argument selects another server executable.

Frontend checks, from `frontend`:

```powershell
npm run build
npm test
```

### Recorded results

The finalized report records these Windows results from **14 November 2026**. They describe those runs and do not imply that the current checkout has just passed new checks.

| Check | Platform | Recorded result | Evidence |
| --- | --- | --- | --- |
| C++ regression suite | Windows | 347 passed, 0 failed | Photographed terminal output |
| API integration suite | Windows | 93 passed, 0 failed | Supplied terminal text |
| Frontend production build | Windows | Successful | Supplied terminal text |
| Frontend Vitest | Windows | 8 passed | Supplied terminal text |
| End-to-end journey | Linux | 28 steps, 0 failed | Recorded Linux run, not rerun on Windows |

<details>
<summary><strong>Windows C++ regression result</strong></summary>

![Terminal output showing 347 C++ checks passed and 0 failed](docs/screenshots/cpp-test-result.png)

</details>

## Documentation

| Document | Download |
| --- | --- |
| Finalized project report | [PDF](reports-documents/Final-Report-Online-Store-Orders.pdf) |
| Presentation | [PowerPoint](reports-documents/Online-Store-Orders-Presentation.pptx) · [PDF](reports-documents/Online-Store-Orders-Presentation.pdf) |
| Speaker notes, demo plan and viva preparation | [PDF](reports-documents/Presentation-Demo-and-Viva-Guide.pdf) |
| Development history | [Phase reports](reports-documents/development-history/) |
| API reference | [API.md](docs/API.md) |
| Windows setup | [WINDOWS_SETUP.md](docs/WINDOWS_SETUP.md) |

## Project Files

| Directory or file | Purpose |
| --- | --- |
| [`backend/include/models/`](backend/include/models/) | Order model |
| [`backend/include/dsa/`](backend/include/dsa/) | Six custom data structures |
| [`backend/include/services/`](backend/include/services/) | Store and delivery planner |
| [`backend/src/`](backend/src/) | C++ business logic, HTTP server and console |
| [`backend/tests/`](backend/tests/) | C++ regression suite and API integration checks |
| [`backend/third_party/`](backend/third_party/) | Unmodified cpp-httplib and nlohmann/json headers |
| [`frontend/`](frontend/) | React application and API-client tests |
| [`data/sample/`](data/sample/) | Original production sample CSVs |
| [`data/test/`](data/test/) | Intermediate-city test graph |
| `data/runtime/` | Local working CSVs, ignored by Git |
| [`docs/`](docs/) | API reference, Windows setup and screenshots |
| [`reports-documents/`](reports-documents/) | Final report, slides and rehearsal guide |
| [`reports-documents/development-history/`](reports-documents/development-history/) | Historical phase reports with original paths and commands |
| [`archive/`](archive/) | Earlier implementation versions, including the standalone Python GUI |
| [`CMakeLists.txt`](CMakeLists.txt) | Shared C++ build and regression-test configuration |

The finalized report and slides retain their original source filenames. Use the paths above and the current setup instructions when running this organized version.

## Limitations

- Local, single-operator demonstration with no authentication, payment handling or cloud deployment.
- Plain BSTs can become unbalanced.
- Single-file saves use temporary-file replacement. Ordered rollback across CSV writes does not provide a fully crash-safe multi-file transaction.
- Exact stop ordering grows factorially and suits small route sets.
- Dependency audit findings remain unresolved in the documented snapshot.

Potential improvements include balanced indexes, transactional persistence and broader datasets.

---

<p align="center">
  <strong>Abdul Rafay Awan</strong><br />
  BS Artificial Intelligence, Semester 3<br />
  Riphah International University, Faculty of Computing<br />
  Supervisor: Sir Moeed Ahmed
</p>

---

## 📜 License

This project is released under the **[MIT License](LICENSE)**.

You are welcome to use, copy, modify and share this project — **but credit is
required**: the copyright notice **"Copyright (c) 2026 Abdul Rafay Awan"** and the
license notice must be included in all copies or substantial portions of the
software. Please also link back to this repository when you build on it.
