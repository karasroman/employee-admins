# 🏢 Demo Employee Management v2.0 (TypeScript Edition)

A modern, dynamic, and accessible single-page application for internal employee management in medium-sized enterprises. This software completely replaces the outdated legacy system and was developed according to modern software standards using **React**, **TypeScript**, **Tailwind CSS (v4)** and **Axios**.

---

## ✨ Features 

* **100% Type Safety:** Full coverage of all data structures with TypeScript to prevent runtime errors during data transfers.
* **Clean Code Architecture (Custom Hook):** The entire filtering, sorting, and pagination logic has been completely extracted from the UI and isolated into a central, reusable custom React hook (`useEmployeeFilterAndSort.ts`).
* **Dual Table Architecture (Switchable):** The dashboard offers real-time switching between two completely different table engines:
    1. *Custom Table:* A tailored, lightweight React table with client-side sorting via JavaScript and a separate pagination component.
    2. *DataTables.net Table:* Integration of the proven industry library via the official React wrapper for high-performance DOM sorting and integrated paging.
* **Deep Linking (Routing with Params):** The system supports parameters in routing (e.g., `/department/IT`). Upon access, the dashboard automatically pre-filters for the corresponding department.
* **Live Search & Filtering:** Real-time search by name as well as filtering by department and work status (Home Office / On-site) directly as you type.
* **Full CRUD Handling:** Add, edit (via an accessible modal dialog), and delete employees using a unified data model.
* **JSON Data Transfer:** Global import and export of the entire employee database as a structured JSON file directly in the app header, featuring integrated data validation and fault tolerance.
* **Stable Table Layout:** No visual shifting or "wobbling" with long texts thanks to fixed column layouts (`table-fixed`) and automatic text truncation (`truncate`).
* **Persistence Layer:** State synchronization via an asynchronous Axios API layer with direct `localStorage` mirroring.
* **Loading Overlay:** A dedicated, animated component protects against impatient multiple clicks (double-submits) during asynchronous saving processes.
* **Internationalization (i18n):** Complete multi-language support (German/English) separated from the components via dedicated JSON files.
* **Accessibility (a11y):** Optimized for screen readers using semantic HTML5, ARIA attributes (`aria-current`, `aria-busy`, `role="dialog"`), and full keyboard navigation.


---

## 📂 Project Architecture (Folder Structure)

The project follows modern development best practices for modular React and TypeScript applications:

```text
src/
├── api/
│   └── employeeApi.ts       # Axios-Wrapper & LocalStorage-Simulations-Layer
├── assets/                  # Bilder, Logos, SVGs
├── components/              # Wiederverwendbare UI-Komponenten (Dumb Components)
│   ├── DataInterface.tsx      # JSON Im- & Exportleiste im Header
│   ├── EditEmployeeModal.tsx  # Barrierefreies Bearbeitungs-Modal
│   ├── EmployeeFilters.tsx    # Live-Suche und Dropdown-Filter
│   ├── EmployeeForm.tsx       # Erfassungsformular für neue Profile
│   ├── EmployeeTableCustom.tsx# Handgeschriebene React-Tabelle mit manuellem Sortier-Sync
│   ├── EmployeeTableDataTables.tsx # Tabelle basierend auf dem DataTables.net-Wrapper
│   ├── LoadingOverlay.tsx     # Globale, asynchrone Wartemaske
│   └── Pagination.tsx         # Numerische Seitensteuerung
├── hooks/                   # Custom React Hooks (Business-Logik)
│   └── useEmployeeFilterAndSort.ts # Zentrale Logik für Filter, Sortierung und Paging
├── i18n/                    # Internationalisierung
│   ├── locales/
│   │   ├── de.json            # Deutsche Übersetzungsdaten (Reines JSON)
│   │   └── en.json            # Englische Übersetzungsdaten (Reines JSON)
│   └── config.ts              # i18next Framework-Initialisierung
├── pages/                   # Seiten-Komponenten (Smart Components / Routen)
│   ├── Analytics.tsx          # Statistische Auswertungen (Home Office vs. Vor Ort)
│   └── Dashboard.tsx          # Hauptverwaltungsoberfläche mit Tabellen-Umschalter
├── types/                   # Globale Typdefinitionen
│   └── employee.ts            # Zentrales Employee-Interface
├── App.tsx                  # Globales Layout, Navigation, Routing & State-Sync
├── index.css                # Globales Tailwind CSS v4 Setup inklusive Custom-Korrekturen
├── main.tsx                 # React-Anwendungseinstiegspunkt mit Typenprüfung
└── vite-env.d.ts            # Ambiente-Deklaration für CSS-Module und Vite-Typen
```

---

## 🛠️ Installation & Local Setup (Getting Started)

### Prerequisites
Make sure **Node.js** is installed on your system.

### 1. Clone the Repository & Change Directory
```bash
git clone https://github.com
cd employee-admins
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start the Development Server
```bash
npm run dev
```
Then open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 💻 Developer Console & Debugging

The application utilizes automatic console logs to make data flow transparent. On every data change (import, add, edit, delete), the current state is output as an interactive, formatted `console.table()`.

To manually query the current storage state in the browser, open the developer tools (**F12**) and type:
```javascript
JSON.parse(localStorage.getItem('mock_employees'))
```

---
## 📝 Lizenz

MIT License - Freie Nutzung für private und kommerzielle Zwecke.

## Author

Roman Karas
