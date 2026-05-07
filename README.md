<div align="center">

# Hi, I'm Usama 👋
### Software Architect · Engineering Leader · Open Source Builder

[![Portfolio](https://img.shields.io/badge/Portfolio-suhk.me-black?style=for-the-badge&logo=google-chrome&logoColor=white)](https://suhk.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-syedusamahaiderkazmi-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/syedusamahaiderkazmi/)
[![Email](https://img.shields.io/badge/Email-info@suhk.me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@suhk.me)
[![Location](https://img.shields.io/badge/Location-Lahore,_Pakistan-green?style=for-the-badge&logo=googlemaps&logoColor=white)](https://suhk.me)

</div>

---

## 🧭 About Me

I'm **Syed Usama Haider Kazmi**, a **Software Architect** with years of experience spanning **mobile, web, and full-stack development**. Over time, I've grown from a hands-on developer into an engineering leader — designing, building, and delivering systems that merge creativity with technical depth.

My journey has taken me through roles as a **mobile app developer**, **backend engineer**, **team lead**, **project manager**, and currently **Director of Product Engineering** at **[Delve Health LLC (USA)](https://delvehealth.com/)** — leading high-performing, globally distributed teams.

I've delivered solutions across **Clinical Trials, Tele-Health, FinTech, MedTech, EdTech, and SaaS** platforms.

> *"Good engineering isn't just about writing code — it's about designing clarity, consistency, and collaboration into every layer of a product."*

---

## 📊 At a Glance

<div align="center">

| 🗓 Years of Experience | 🚀 Completed Projects | 😊 Happy Clients |
|:---:|:---:|:---:|
| **10+** | **30+** | **20+** |

</div>

---

## 🛠 Tech Stack & Skills

### Languages & Frameworks
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)

### Architecture & Engineering
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat-square&logo=postman&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth_2.0-EB5424?style=flat-square&logo=auth0&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-0052CC?style=flat-square&logo=apachedubbo&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlebigquery&logoColor=white)

### Tools & Platforms
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![DataTables](https://img.shields.io/badge/DataTables-1C1C1C?style=flat-square&logo=datatables&logoColor=white)
![SheetJS](https://img.shields.io/badge/SheetJS-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![IoT](https://img.shields.io/badge/IoT_Devices-00979D?style=flat-square&logo=arduino&logoColor=white)

---

## 🔬 Architecture Principles

> *Every project I lead follows the same foundation — **clarity, modularity, and adaptability**.*

I've defined a set of architecture principles that guide how I design, structure, and scale systems:

- **Modular Codebase Structure** — Components are independently deployable and replaceable
- **API-First, Integration-Ready Design** — Every system is built to integrate cleanly
- **Clear Separation of Layers & Services** — Domain-driven structure prevents coupling
- **Scalable Build & Deployment Pipelines** — CI/CD from the start, not as an afterthought
- **Clean Data Models** — Normalized, indexed, and built for reporting and scale
- **Consistent Naming Conventions** — Predictable structure reduces cognitive overhead

---

## 📁 Case Studies

### 🏥 Case A — Clinical StudyPal (Delve Health LLC)

**Role:** Director of Product Engineering & Development  
**Domain:** Clinical Trials · ePROs · eCRFs · eConsents · Tele-Health · IoT

**The Challenge:**  
Delve Health's clinical trial platform had grown into a tightly coupled monolith. Feature delivery was slow, IoT device onboarding was manual and fragile, and the system couldn't support multiple concurrent trials at scale.

**The Architecture:**  
Re-engineered the entire platform into a **modular-driven SaaS system**. Each trial module was decoupled into independently configurable units, allowing multi-trial operations to run in parallel without interference. Introduced role-based precision access across all system layers.

**Key Technical Decisions:**

- Designed a **plug-and-play OAuth 2.0 layer** for wearable and IoT device integration — enabling any device to onboard via a standardized authentication handshake
- Built a **BigQuery-powered data warehouse** to handle large-scale, concurrent datasets generated across multiple active trials
- Modularized ePRO, eCRF, and eConsent flows so each could be configured and deployed independently per trial
- Established coding standards, architectural documentation, and team workflows across a global engineering team

**Results:**

| Metric | Outcome |
|--------|---------|
| Feature delivery speed | **4× faster** |
| IoT device onboarding | **80% faster** |
| Concurrent trial support | **Scalable across multiple active trials** |
| Data pipeline | **Large-scale, high-volume handling** |

---

### 🧰 Case B — DataFinder (Open Source · Laravel Ecosystem)

**Role:** Creator & System Architect  
**Domain:** Developer Tools · Data Engineering · Laravel Ecosystem  
**License:** MIT · [GitHub Repo](https://github.com/SyedUsamaHaiderKazmi/datafinder) · [Documentation](https://datafinder.suhk.me)

**The Problem:**  
Every data-driven Laravel module required developers to reinvent the same search, filtering, and export logic — repetitive, inconsistent, and hard to maintain at scale.

**The Solution:**  
Built a **developer-first data interaction framework** that eliminates boilerplate. DataFinder provides a single modular config file per module — define columns, relationships, filters, conditionals, exports, and row actions once and DataFinder handles the rest.

**Architecture Highlights:**

- **Config-driven system** — one file per module covers everything: Eloquent queries, JOINs, filter conditions, export formats, and row-level actions
- **Two-layer export pipeline** — backend retrieves data in memory-efficient chunks; frontend SheetJS renders multi-sheet exports in real time
- **Stub-based configuration** — generate module scaffolding with a single Artisan command
- **Recursive data awareness** — handles nested relationships and complex joins declaratively
- **AJAX-first architecture** — all search and filter operations via a single AJAX request, keeping frontend and backend cleanly decoupled

**Core Capabilities:**

| Feature | Description |
|---------|-------------|
| 🔍 Dynamic Multi-Table Search | Cross-table queries with automatic JOINs |
| 🔎 Advanced Multi-Filter Search | Stack multiple filters, multi-value, text + filter combined |
| 📊 Conditional & Aggregate Queries | `where`, `groupBy`, `having`, and aggregates supported |
| ⚡ Flexible Table Configurations | Single config per module for columns, filters, and relationships |
| 🎯 Custom Row Actions | Edit, approve, export — row-level actions built in |
| 📈 Performance at Scale | Handles 100k+ rows per export with minimal memory usage |
| 📦 Multi-Sheet Exports | CSV, XLSX, XLS from the same config — chunk-based, concurrent |

**Results:**

| Metric | Outcome |
|--------|---------|
| Rows per export | **100k+ with minimal memory** |
| Export formats | **CSV, XLSX, XLS** |
| Setup time | **Single Artisan command** |
| License | **MIT — Open Source** |

**Philosophy:**  
DataFinder reflects a core engineering belief — *abstraction with control*. Developers get powerful defaults and a clean API without sacrificing flexibility or transparency into what the system is doing.

---

## 📂 Repositories

| Repository | Description | Stack |
|------------|-------------|-------|
| [**datafinder**](https://github.com/SyedUsamaHaiderKazmi/datafinder) | Laravel package for dynamic search, filtering & exporting with DataTables | PHP · JavaScript · Blade |
| [**laravel-menu-builder**](https://github.com/SyedUsamaHaiderKazmi/laravel-menu-builder) | WordPress-style drag & drop menu builder for Laravel 9.x | JavaScript |

---

## 📬 Get in Touch

I'm always open to interesting projects, architecture discussions, and collaboration.

- 🌐 **Portfolio:** [suhk.me](https://suhk.me)
- 📧 **Email:** [info@suhk.me](mailto:info@suhk.me) · [usamakazmi.uk@gmail.com](mailto:usamakazmi.uk@gmail.com)
- 💼 **LinkedIn:** [syedusamahaiderkazmi](https://www.linkedin.com/in/syedusamahaiderkazmi/)
- 📍 **Location:** Lahore, Pakistan

---

<div align="center">

*Crafting Innovative Web & Mobile Apps — From Developer to Architect, Building Systems that Last.*

</div>
