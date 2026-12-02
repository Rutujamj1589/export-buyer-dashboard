# 🌐 ExportAI — B2B Buyer Discovery & Outreach Dashboard


**ExportAI** is a responsive B2B trade-intelligence and lead-management web dashboard designed to streamline international buyer discovery, contact validation, lead classification, and outreach workflows for Indian exporters.

🔗 **Live Application:** [exportaibuyer.netlify.app](exportaibuyer.netlify.app)  
💻 **Source Code:** [https://github.com/Rutujamj1589/export-buyer-dashboard](https://github.com/Rutujamj1589/export-buyer-dashboard)

---

## 📌 Problem Statement & Solution

Exporters looking to enter international markets (such as the USA, UK, Germany, and UAE) often spend hours manually gathering showroom, wholesaler, and importer contacts across search engines, business directories, and LinkedIn—frequently resulting in duplicate records, invalid email syntax, and unorganized spreadsheets.

**ExportAI** consolidates this entire workflow into a single, lightweight browser interface:
1. **Extracts & Centralizes Leads** by product category, target country, city, and discovery source.
2. **Enforces Data Hygiene** automatically through real-time duplicate blocking and syntax validation.
3. **Prioritizes High-Value Prospects** by segmenting B2B wholesale buyers from B2C individual leads.
4. **Accelerates Outreach & Reporting** via an integrated email + catalog modal and one-click CSV export.

---

## ✨ Key Features

* **Multi-Source Buyer Discovery & Manual Lead Entry:** Query simulated API endpoints across multiple channels (*Google Search & Maps, LinkedIn, ImportYeti, Business Directories*) or manually log offline/cold-call leads into a unified table.
* **Automated Duplicate Prevention:** Checks incoming records against existing email entries in real time to prevent redundant data storage and accidental repeat outreach.
* **Real-Time Email Syntax Validation & Cleanup:** Parses email structure (`@` and domain placement) to flag malformed addresses (`Invalid Syntax`) and provides a one-click **Purge Invalid Emails** utility.
* **AI-Style B2B / B2C Lead Segmentation:** Categorizes contacts into **B2B** (showrooms, importers, wholesalers) and **B2C** (individual consumers) with multi-criteria dropdown filters.
* **Live KPI Analytics Bar:** Dynamically recalculates **Total Extracted Leads**, **Validated Emails**, **B2B Buyers**, and **Outreach Emails Sent** upon every state mutation.
* **Interactive Outreach Modal:** Pre-fills personalized B2B pitch templates with a simulated product catalog PDF attachment and tracks sent status per lead.
* **Client-Side CSV / Excel Export:** Generates and downloads a clean `.csv` database directly in the browser using native JavaScript `Blob` APIs—requiring zero backend dependencies.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Markup** | HTML5 (Semantic) | Accessible structure, KPI cards, responsive table, and modal dialog |
| **Styling** | CSS3 (Custom Properties, Grid, Flexbox) | Clean dashboard layout, status badges, and mobile-first responsiveness |
| **Logic & State** | Vanilla JavaScript (ES6) | State management, filtering, deduplication, validation, and `Blob` CSV generation |
| **Version Control** | Git & GitHub | Source code management and continuous integration trigger |
| **Deployment** | Netlify | Automated CI/CD hosting directly from the `main` branch |

---

## 📂 Project Structure

```text
export/
├── index.html      # Core dashboard layout, responsive CSS styles, and outreach modal
├── app.js          # Application state, discovery engine, validation, filtering & CSV export
└── README.md       # Project documentation
```

---

## 🚀 Getting Started Locally

No build tools, bundlers, or package installations are required to run this project.

1. **Clone the repository:**
   ```bash
   git clone https://github.com.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd export
   ```
3. **Launch in your browser:**
   * Open `index.html` directly in any modern browser, **or**
   * Use the **Live Server** extension in VS Code (`Port 5500`).

---

## 🔮 Future Enhancements

* **Live Backend & REST API Integration:** Connect a Node.js + Express backend with MySQL/PostgreSQL persistence and real third-party enrichment APIs.
* **SMTP / Gmail API Integration:** Replace simulated outreach with OAuth2 Gmail API sending and open-rate tracking.
* **Bulk CSV Import:** Allow users to upload existing `.csv` lead sheets for automated cleaning and deduplication.

---


