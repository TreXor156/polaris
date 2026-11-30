# polaris
# 🧭 Project Polaris — Enterprise Knowledge & Enablement Engine

**Project Polaris** is a serverless internal knowledge base and enablement portal built on **GitHub Pages**, **Google Sheets**, **Google Apps Script**, and the **Gemini API**.

🔗 **Live Portal:** [https://trexor156.github.io/polaris/](https://trexor156.github.io/polaris/)

---

## ✨ Key Features

* **Headless CMS:** Uses Google Sheets (`Polaris_Database`) queried via the Google Visualization JSON API (`gviz/tq`).
* **Automated Ingestion & AI Tagging:** Subject Matter Experts submit playbooks via a Google Form. Google Apps Script (`onFormSubmit`) calculates 90-day review dates and calls the **Gemini API** (`gemini-3.5-flash`) to auto-generate 3–5 tags if left blank.
* **Live Search & Filtering:** Real-time keystroke search across books and chapters, paired with dynamic category tabs and popular tag pills.
* **Role-Based Access Control:** Supports `Learner`, `Creator`, and `Admin` roles via an Identity Gate modal (with one-click demo logins), hiding `ARCHIVED` chapters and governance controls from Learners.
* **Document Governance:** Tracks version, last reviewed date, and scheduled review dates with automated 90-day `PENDING_REVIEW` flagging.
* **Markdown Reader & Gamification:** Renders Markdown (`marked.js` + Tailwind Typography) with a chapter directory sidebar, progress tracking synced via Apps Script (`doGet`/`doPost`), and Patron Library Card milestone stamps.

---

## 🏗️ System Architecture

```text
┌────────────────────┐     ┌───────────────────────────┐     ┌─────────────────────────┐     ┌────────────────────┐
│   Google Forms     │     │    Google Apps Script     │     │      Google Sheets      │     │    GitHub Pages    │
│ (SME Intake Form)  │────▶│  • onFormSubmit Pipeline  │────▶│   (Polaris_Database)    │◀───▶│  (Static Web App)  │
└────────────────────┘     │  • Gemini API Auto-Tags   │     │  • Books & Pages (GViz) │     │  • Tailwind CSS    │
                           │  • doGet / doPost API     │     │  • Users & Progress     │     │  • Vanilla JS      │
                           └───────────────────────────┘     └─────────────────────────┘     └────────────────────┘
```

* **Frontend:** HTML5, Tailwind CSS (CDN + Typography Plugin), Vanilla JS, `marked.js`
* **Backend & Database:** Google Apps Script (`doGet`/`doPost` + `onFormSubmit`), Google Sheets (`gviz/tq`)
* **AI & Hosting:** Gemini API (`gemini-3.5-flash`), GitHub Pages (`main` branch `/root`)

---

## 📂 Repository Structure

```text
polaris/
├── index.html      # UI shell, Identity Gate, Library Card drawer & Architecture modal
├── app.js          # Data fetch/sync engine, RBAC, search/filtering, Markdown reader & badges
└── README.md       # Project documentation and setup guide
```

---

## 🗄️ Database Schema (`Polaris_Database`)

| Tab Name | Key Columns |
| :--- | :--- |
| **`Books`** | `book_id`, `title`, `category`, `description`, `owner_poc`, `total_pages`, `created_at`, `last_updated`, `status` |
| **`Pages`** | `page_id`, `book_id`, `page_number`, `title`, `body_markdown`, `tags`, `version`, `document_owner`, `last_reviewed_date`, `next_review_due`, `status` |
| **`Users`** | `user_id`, `email`, `full_name`, `role` (`Learner`, `Creator`, `Admin`), `department`, `status` |
| **`User_Progress`** | `user_id`, `book_id`, `pages_read_json`, `completion_percentage`, `is_completed`, `stamp_unlocked`, `last_active_at` |
| **`Version_Logs`** | `log_id`, `page_id`, `version`, `changed_by`, `change_summary`, `timestamp` |

---

## 🚀 Setup & Replication

1. **Database:** Create a Google Sheet named `Polaris_Database` with the tabs above and set general sharing to **Anyone with the link can view**.
2. **Ingestion Script:** Link a Google Form to a response sheet, open **Extensions > Apps Script**, add the `onFormSubmit` script with your **Google AI Studio API Key** (`GEMINI_MODEL = "gemini-3.5-flash"`), and attach an `On form submit` trigger.
3. **Sync Web App:** In `Polaris_Database`, open **Extensions > Apps Script**, deploy `doGet(e)` and `doPost(e)` as a Web App (**Execute as:** *Me*, **Who has access:** *Anyone*), and copy the `/exec` URL.
4. **Configure & Deploy:** Update `SPREADSHEET_ID` and `WEB_APP_URL` in `app.js`, push to `main`, and enable **GitHub Pages** (`main` branch, `/root`).

---

## 👤 Author

**Nil Amirul Hamzah** ([LinkedIn](https://www.linkedin.com/in/nil-amirul-hamzah))  
*Portfolio demonstration project built with sample data.*
````

