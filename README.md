# Kaziranga National Park Wildlife Sanctuary DBMS

A state-of-the-art, high-fidelity **Database Management System (DBMS) Portal** designed specifically for **Kaziranga National Park & Tiger Reserve**, Assam, India. This project combines a robust **Oracle SQL Database architecture** with a dynamic, highly polished, light-themed web interface for sanctuary operations, tracking, and tourism management.

---

## 🌟 Key Features

1. **Oracle SQL Parity**: A professionally designed relational schema (`schema.sql`) with full constraint validation (`PRIMARY KEY`, `FOREIGN KEY ON DELETE CASCADE`, `CHECK`), perfect for Oracle Database instances.
2. **Midnight Jungle Aesthetic**: A sleek web interface designed with custom Vanilla CSS featuring a light-themed active workspace contrasted with a beautiful dark navigation sidebar showing tree silhouettes and bark texturing.
3. **High-Density Datasets**:
   - **Animals**: 100+ tracked individuals across the "Big Five" (One-Horned Rhinoceros, Royal Bengal Tiger, Asian Elephant, Wild Water Buffalo, Swamp Deer) with unique checkup histories.
   - **Visitors**: 120+ realistic visitor records, including clear classification for adults and children (under 13).
   - **Staff**: 20+ range guards, anti-poaching officers, field directors, and veterinarians organized by **operational divisions** with realistic **Indian Rupee (₹)** monthly salaries matching Indian Forest Service standards.
4. **Interactive Oracle SQL Console**: A stylized dark-mode console built right into the **Settings** panel with high-contrast syntax highlighting for direct schema export and printing.
5. **Interactive Operations**: Fully functional dynamic models to add new animal records, staff members, or visitors, immediately updating live dashboard counts and analytics.
6. **Detailed Ecological Narrative**: Over 3 A4 pages of maturely formulated history, conservation timelines, UNESCO values, and planned future ecological corridors.

---

## 🗄️ Database Architecture (Oracle SQL Schema)

The core relational database model comprises the following tables:

*   `Sanctuary`: Details the sanctuary's geographic specs, area, and administrative head office.
*   `Zone`: Models the 6 core active ranges of Kaziranga (Kohora, Bagori, Agaratoli, Burapahar, Panpur, and Biswanath).
*   `Animal`: Maintains individual records of tracked wildlife, health statuses, and their specific range assignments.
*   `Staff`: Holds employee information grouped by park division (Administration, Range Protection, Health & Research, and Anti-Poaching).
*   `Visitors` & `Visit`: Manages tourist footfall data, contact details, entry/exit timestamps, and age-based profiling.
*   `Visit_Zone_Mapping`: Resolves the M:N relationship tracking tourist activity across different park ranges.

---

## 🛠️ Tech Stack

*   **Core Structure**: HTML5, Vanilla JavaScript (ES6+ Modules)
*   **Styling**: Custom CSS3, Google Fonts (Inter, Outfit, Fira Code)
*   **Icons**: Lucide Icons
*   **Build tool & Server**: Vite Dev Server
*   **Target DBMS**: Oracle Database 19c/21c Express Edition

---

## 🚀 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your computer.

### Local Setup
1. Extract the downloaded project zip folder (`kaziranga_wildlife_dbms.zip`).
2. Open your terminal/command prompt and navigate into the extracted folder:
   ```bash
   cd wildlife-sanctuary-dbms
   ```
3. Install the dependencies:
   ```bash
   npm install
   ```
4. Start the local server:
   ```bash
   npm run dev
   ```
5. Open your browser and go to: **`http://localhost:5173/`**

---

## 📄 Schema Export

To run the SQL tables on an actual Oracle Database:
1. Open the web portal and click on **Settings**.
2. Scroll to the **Oracle SQL Console**.
3. Select and copy the DDL script or click the **Export DDL / Print** button to generate a clean PDF/paper schema layout!
