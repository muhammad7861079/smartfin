# SmartFin

### An Object-Oriented Cash-Flow Forecasting, Commitment Scheduling, and Safe-to-Spend Simulation Engine

[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![GUI Framework](https://img.shields.io/badge/GUI-PySide6%20%2F%20Qt6-green.svg)](https://www.qt.io/qt-for-python)
[![ORM Database](https://img.shields.io/badge/database-SQLAlchemy%202.x%20%2F%20SQLite-orange.svg)](https://www.sqlalchemy.org/)
[![Security](https://img.shields.io/badge/security-Argon2id-red.svg)](https://github.com/hynek/argon2-cffi)
[![PDF Engine](https://img.shields.io/badge/reports-ReportLab-darkblue.svg)](https://www.reportlab.com/)
[![Tests](https://img.shields.io/badge/tests-343%20passed-brightgreen.svg)](tests/)

---

## Academic Project Details

- **Course**: CS2012 – Introduction to Object-Oriented Programming
- **Semester**: Fall 2026
- **Section**: BSFT-3B
- **Instructor**: Magdalene Gloria
- **Development Team**:
  - **Muhammad Mehdi** — `25K-5653`
  - **Ahsan Iqbal** — `25K-5649`
  - **Zain Ali** — `25K-5585`

---

## Executive Overview

Traditional budgeting tools operate almost entirely in the rearview mirror, cataloging expenses only after money has already left an account. For students, freelancers, and salaried workers in Pakistan, financial shortfalls rarely stem from poor record-keeping—they happen because future commitments outpace incoming cash, creating a deceptive **Liquidity Trap**.

**SmartFin** is a predictive, offline-first personal financial management application built with Python and PySide6. It projects future cash flow across a 30-day horizon, enforces statutory reserve limits, schedules Pakistani rotating committee installments (ROSCAs / *Kameties*), simulates "What-If" purchase decisions at 60 FPS, and generates institutional-grade Solvency Audit Statements delivered locally and via background SMTP email.

---

## Core Object-Oriented Programming (OOP) Architecture

SmartFin was engineered from the ground up to demonstrate mastery of classical and modern Object-Oriented Programming principles:

| OOP Pillar / Structure | Concrete Implementation in SmartFin | Primary Source Location |
| :--- | :--- | :--- |
| **Classes & Objects** | Real-world domain entities modeled with rich behavior: `User`, `Account`, `Transaction`, `Budget`, `Commitment`, `SavingsGoal`, and application service orchestrators. | `src/smartfin/data/models.py`<br/>`src/smartfin/services/` |
| **Encapsulation** | Strict data hiding: internal monetary amounts stored as integer `paisas` to prevent floating-point drift. Balances, password hashes, and reserve limits are protected and only exposed via `@property` getters and mutated via validated domain service methods. | `src/smartfin/data/models.py`<br/>`src/smartfin/services/account_service.py` |
| **Inheritance & Polymorphism** | SQLAlchemy Single-Table Inheritance (STI): Base `Account` specializes into `BankAccount`, `WalletAccount`, `CreditAccount`, and `CashAccount`. Base `Commitment` specializes into `CommitteeCommitment` (Pakistani ROSCA). Overridden methods (`get_usable_liquidity()`, `calculate_outflow_fee()`) dynamically enforce FBR withholding taxes, tiered wallet fees, and credit line liabilities. | `src/smartfin/data/models.py` |
| **Abstraction & Strategy Pattern** | Abstract Base Class `CashFlowForecaster(abc.ABC)` with abstract methods `calculate_safe_to_spend()` and `project_daily_balances()`. Concrete strategy interchangeable forecasters: `DeterministicForecaster`, `BurnRateForecaster`, and `ConservativeStressForecaster`. | `src/smartfin/domain/forecasting.py` |
| **Priority Queue (`heapq`)** | Upcoming financial obligations are ordered in an `O(N log N)` min-heap priority queue by `(due_date, priority_weight, -amount_paisas, id)` with `@functools.total_ordering`, identifying cash-flow bottlenecks before they occur. | `src/smartfin/domain/scheduling.py`<br/>`src/smartfin/data/models.py` |
| **Command Pattern (Undo/Redo)** | Reversible transaction and financial mutation tracking via `CommandStackManager` supporting universal `Ctrl+Z` / `Ctrl+Y` and state snapshots with full UI synchronisation. | `src/smartfin/services/command_service.py`<br/>`src/smartfin/ui/main_window.py` |

---

## Key Features & Capabilities

1. **Light-Minimalist Executive UI**: Clean Daylight Minimalist fintech interface (Stripe/Linear aesthetic) built with PySide6, featuring responsive 12-column Bento layouts, custom `QPainter` vector runway curves, progress bars, and high-contrast typography.
2. **Polymorphic Multi-Account Ledger**: Manage Bank accounts (with FBR non-filer withholding tax & reserve floors), Mobile Wallets (SadaPay, Nayapay, Easypaisa with tiered cash-out fees), Cash in hand, and Credit cards with available limit checking.
3. **Priority Queue Solvency Scheduler**: `heapq` min-heap algorithm evaluating future obligations day-by-day to spot solvency bottlenecks before they happen.
4. **Pakistani Committee (ROSCA) Engine**: Track monthly pool contributions, turn assignment, payout schedules, and locked obligations.
5. **Interactive What-If Simulation Studio**: Real-time slider engine evaluating discretionary purchase decisions against projected 30-day runway curves.
6. **Institutional-Grade Solvency Audit PDF**: Commercial banking-grade single-page statement built using `reportlab.platypus` and vector graphics, featuring dynamic liquidity schedules, risk disclosures, and SHA-256 integrity signatures.
7. **Automated Dual-Action Background Email**: Asynchronously transmits exported Solvency Audit PDFs via a dedicated background `QThread` and SMTP (configured via `.env`) to the authenticated user.
8. **Command Palette (`Ctrl+K`)**: Rapid keyboard-driven navigation, system actions, and instant Evaluator Mode demo preset seeding.
9. **Universal Undo/Redo Engine (`Ctrl+Z` / `Ctrl+Y`)**: Seamlessly reverts and re-applies changes across accounts, transactions, commitments, budgets, and goals.
10. **Zero-Cloud Argon2id Security**: Local cryptographic authentication and offline recovery-key protocol with zero third-party cloud vulnerabilities.

---

## Technology Stack

- **Language**: Python 3.11+
- **Desktop Framework**: PySide6 (Qt 6.11.2 Widgets, Core, GUI)
- **Database & ORM**: SQLite 3 with SQLAlchemy 2.0 (Single-Table Inheritance, Cascades, Foreign Keys ON)
- **Database Migrations**: Alembic 1.20
- **Cryptography**: `argon2-cffi` (Argon2id password hashing & offline recovery)
- **Reporting Engine**: ReportLab 5.1 & Pillow (vector drawings, Platypus flowables)
- **Packaging**: PyInstaller 6.22 (UPX-compressed, stripped slim distribution)
- **Testing**: pytest & pytest-qt (343 automated unit, integration, and UI tests)

---

## Installation & Running

### Option A: Running from Source (`.venv`)

```powershell
# 1. Clone or navigate into the repository root
cd "SmartFin Antigravity"

# 2. Activate the virtual environment
.\.venv\Scripts\Activate.ps1   # Windows PowerShell
# source .venv/bin/activate    # Linux / macOS

# 3. Ensure database migrations are current
.\.venv\Scripts\alembic.exe upgrade head

# 4. Launch the application
.\.venv\Scripts\python.exe -m smartfin
```

### Option B: Running the Packaged Standalone Executable

SmartFin is pre-packaged as an ultra-slim, self-contained Windows executable requiring zero external dependencies or Python runtimes:

```powershell
# Launch the standalone binary directly:
.\dist\SmartFin\SmartFin.exe
```

---

## Evaluator Quick Start (Demo Presets)

For evaluation and demonstration purposes, SmartFin includes built-in Pakistani economic profile seeders accessible via the **Command Palette** (`Ctrl+K`):

1. Launch SmartFin and log in (or create an account).
2. Press **`Ctrl+K`** to open the Command Palette.
3. Select an evaluation preset:
   - **Preset 1: Solvent Student** (`SadaPay + Bank Account + Semester Fee Commitment`).
   - **Preset 2: Bottleneck Committee** (`ROSCA Kameti Installment + Cash Flow Timing Deficit`).
   - **Preset 3: High-Burn Freelancer** (`Multi-Wallet Inflows + High Discretionary Burn Rate`).
4. Navigate to **Safe to Spend** or **Reports** and click **Export Solvency Audit PDF** to view the single-page executive statement and test the background email delivery.

---

## Running the Automated Test Suite

SmartFin maintains comprehensive test coverage across domain logic, scheduling algorithms, polymorphic accounts, services, and UI components:

```powershell
# Run the complete test suite (343 tests):
.\.venv\Scripts\pytest.exe

# Run UI button and visual contrast tests specifically:
.\.venv\Scripts\pytest.exe tests/test_ui_button_audit.py tests/test_ui_visual_audit.py
```

---

## Project Structure

```
SmartFin Antigravity/
├── assets/                 # Brand assets, icons, and vector graphics
├── docs/                   # UML class diagrams & technical architecture
│   └── ARCHITECTURE_AND_UML.md
├── migrations/             # Alembic database schema migrations
│   └── versions/
├── src/
│   └── smartfin/
│       ├── __init__.py     # Package initialization & versioning (v2.0.0)
│       ├── __main__.py     # Module execution entry point
│       ├── app.py          # Application bootstrap & lifecycle management
│       ├── config.py       # Configuration tokens & SMTP settings
│       ├── data/           # SQLAlchemy 2.0 ORM models & repository layer
│       │   ├── base.py     # Base Declarative & TimestampMixin
│       │   ├── database.py # SQLite engine & session management
│       │   ├── models.py   # Polymorphic Account, Transaction, Commitment, etc.
│       │   └── repository.py # Generic CRUD and custom query repositories
│       ├── domain/         # Pure domain logic & algorithms
│       │   ├── forecasting.py # Strategy pattern (Deterministic, BurnRate, Stress)
│       │   └── scheduling.py  # Priority Queue (heapq) commitment scheduler
│       ├── services/       # Decoupled application business services
│       │   ├── account_service.py      # Account CRUD & polymorphic rules
│       │   ├── auth_service.py         # Argon2id auth & offline recovery
│       │   ├── budget_service.py       # Category budget tracking
│       │   ├── command_service.py      # Universal Undo/Redo command stack
│       │   ├── commitment_service.py   # Bill & ROSCA committee operations
│       │   ├── demo_seeder_service.py  # Evaluator mode demo data presets
│       │   ├── email_service.py        # Async QThread SMTP PDF dispatcher
│       │   ├── pdf_export_service.py   # Single-page ReportLab PDF generator
│       │   ├── safe_to_spend_service.py# Safe-to-Spend orchestration
│       │   └── transaction_service.py  # Inflows, outflows, and transfers
│       └── ui/             # PySide6 Presentation Layer
│           ├── auth_dialog.py          # Login, Registration & Password Reset
│           ├── main_window.py          # Executive Application Shell & Topbar
│           ├── theme.py                # Daylight Minimalist QSS Design System
│           ├── dialogs/                # Command palette & modal dialogs
│           ├── pages/                  # Responsive 12-column Bento pages
│           └── widgets/                # Vector charts, progress bars & gauges
├── tests/                  # Automated test suite (343 tests)
├── .env                    # Local environment variables & SMTP configuration
├── alembic.ini             # Alembic database configuration
├── pyproject.toml          # Project package manifest
├── README.md               # Main project documentation
└── SmartFin.spec           # PyInstaller packaging specification
```

---

## License & Academic Integrity

Developed for **CS2012 – Introduction to Object-Oriented Programming**, Fall 2026. All source code and design patterns reflect original work submitted for academic evaluation.
