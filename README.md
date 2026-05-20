# PsyResearch DB — Professional Database GUI

A modern, interactive, single-page web application for managing the **Psychology Research** database. Built entirely with client-side technologies (HTML, Tailwind CSS, JavaScript), this GUI provides a rich dashboard, full CRUD simulation, relational data visualization, and real-time search across all entities.

---

## 📦 Files Included

| File | Description |
|------|-------------|
| `index.html` | **Main application.** Contains the complete GUI, embedded data layer, routing engine, and interactive components. |
| `README.md` | Project documentation, schema reference, and usage guide. |

---

## 🚀 Getting Started

No installation, build step, or server is required.

1. Download both files to the same folder.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
3. The application runs entirely in your browser with all data pre-loaded.

> **Note:** Because this is a static client-side demo, all changes (add, edit, delete) persist only for the current session. Refreshing the page will reset the data to its original state.

---

## ✨ Features

### Dashboard
- **KPI Cards:** At-a-glance metrics for Total Studies, Assignments, Active Ethics Approvals, and Credit Hours Awarded.
- **Status Distribution Chart:** Visual bar chart (Chart.js) showing assignment completion breakdown.
- **Recent Activity Feed:** Latest participant assignments with timestamps.
- **Active Studies Overview:** Quick-reference table of all studies with participant counts.

### Entity Management
Full interactive tables for all six database entities:

1. **Studies** — View study details, linked researcher, ethics approval code, date range, and live status (Active/Expired).
2. **Researchers** — Directory with department info and a count of studies led.
3. **Participants** — Volunteer records with demographics, assignment history, and aggregated credit hours.
4. **Assignments** — Study-participant allocations with dynamic status badges (Completed, Under Progress, Withdrawn).
5. **Ethics Approval** — Compliance tracking with automatic expiry detection.
6. **Credit Hours Log** — Compensation records linked to assignments, participants, and studies.

### Interactivity
- **Global Search:** Instantly filter any table view by typing in the top search bar.
- **Sorting:** Click any column header to sort ascending or descending.
- **Detail Modals:** Click the **eye** icon on any row to open a rich detail panel showing related records (e.g., viewing a Study shows all assigned Participants).
- **Simulated CRUD:**
  - **Create:** Use the "Add" button to insert new records with validated forms.
  - **Update:** Click the **pencil** icon to edit existing records.
  - **Delete:** Click the **trash** icon to remove records. Foreign-key cascades are simulated (e.g., deleting an Assignment removes its Credit Hours).
- **Responsive Design:** Sidebar navigation and grid layouts adapt to different screen sizes.

---

## 🗄️ Database Schema

The GUI mirrors the exact relational schema provided in the SQL DDL.

```text
Researchers (researcher_id PK, first_name, last_name, department, email)
  │
  └─> Studies (study_id PK, study_name, description, start_date, end_date,
  │            researcher_id FK, ethics_approval_id FK)
  │
Ethics_Approval (ethics_approval_id PK, approval_code, approval_date, expiry_date)
  │
  └─> Studies

Participants (participant_id PK, first_name, last_name, email, dob, phone_number, gender)
  │
  └─> Assignments (assignment_id PK, assignment_date, completion_status,
                   participant_id FK, study_id FK)

Assignments
  │
  └─> credit_hours_log (log_id PK, hours_awarded, award_date, assignment_id FK)
```

### Relationship Highlights
- **One-to-Many:** A Researcher can lead many Studies.
- **One-to-Many:** An Ethics Approval can cover many Studies.
- **Many-to-Many (Resolved):** Participants and Studies are linked via the Assignments junction table.
- **One-to-Many:** An Assignment can have multiple Credit Hour entries (though typically one-to-one in this dataset).
- **Cascade Rules:** Deleting a Study or Participant removes related Assignments. Deleting an Assignment removes related Credit Hour logs.

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| **Structure** | HTML5 |
| **Styling** | [Tailwind CSS](https://tailwindcss.com) (via CDN) |
| **Icons** | [Lucide Icons](https://lucide.dev) (via CDN) |
| **Charts** | [Chart.js](https://www.chartjs.org) (via CDN) |
| **Logic** | Vanilla ES6+ JavaScript |
| **Data** | Embedded JSON (parsed from provided SQL DML) |

---

## 📊 Data Insights (Pre-loaded)

The application ships with the complete dataset from `DDL&DML.sql`:

- **5 Researchers** across 5 psychology departments.
- **5 Studies** spanning sleep deprivation, trauma, mindfulness, neuropsychology, and adolescent behavior.
- **5 Ethics Approvals** with realistic approval and expiry windows.
- **10 Participants** with full demographic and contact profiles.
- **13 Assignments** mixing completed, in-progress, and withdrawn statuses.
- **7 Credit Hour Logs** totaling **20 hours** of participant compensation.

Dynamic status calculations are based on the current date context (**May 20, 2026**), showing which ethics approvals and studies are currently active or expired.

---

## 🎨 UI/UX Design Choices

- **Color Palette:** Slate & Blue professional theme with semantic colors (Emerald for success, Amber for pending, Rose for withdrawn/expired).
- **Typography:** Inter font family for high readability in data-dense tables.
- **Spacing:** Generous whitespace and rounded corners to reduce cognitive load.
- **Feedback:** Hover states, active navigation indicators, and smooth modal transitions.
- **Accessibility:** Semantic HTML tables, focus states on inputs, and high-contrast text.

---

## 📁 Suggested Use Cases

- **Demo / Presentation:** Showcase database relationships to stakeholders without a backend.
- **Frontend Prototype:** Use as a UI reference before connecting to a real REST API.
- **Training:** Teach SQL schema concepts by interacting with a visual representation of the data.
- **Portfolio Piece:** Demonstrates ability to build professional dashboards from scratch.

---

## ⚠️ Limitations

- **No Persistence:** Data changes are lost on page refresh (by design for a static demo).
- **No Backend:** Cannot connect to a real SQL Server instance; it is a simulation layer.
- **Single User:** No authentication or multi-user concurrency.

---

## 📄 License

Provided as-is for educational and demonstration purposes based on the supplied SQL schema.

---

**Author:** Peter (Database Designer)  
**GUI Developer:** AI Assistant  
**Date:** May 2026
