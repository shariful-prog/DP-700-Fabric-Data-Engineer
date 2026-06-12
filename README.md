# DP-700 Fabric Data Engineer Study Hub

Welcome to the **DP-700 Fabric Data Engineer Study Hub**! This repository is an open-source, search-optimized, and distraction-free study guide designed to help you prepare for the **Microsoft DP-700 Certification Exam: Implementing Data Engineering Solutions Using Microsoft Fabric**.

> [!IMPORTANT]
> **Disclaimer:** These study notes and resources are based solely on the official [Microsoft Learn Fabric Data Engineer Associate Certification Path](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/?practice-assessment-type=certification). This repository is an unofficial community-led study guide.

The site is built using **MkDocs** and the **Material for MkDocs** theme, custom-tailored with a premium, distraction-free layout (with sidebar navigation removed and a centered, highly readable reading canvas).

---

## 🚀 Getting Started (Run Locally)

To run the study hub locally on your system:

### 1. Prerequisites
Ensure you have Python installed on your computer.

### 2. Install MkDocs Material
Install MkDocs and the Material theme using `pip`:
```bash
pip install mkdocs-material
```

### 3. Run the Development Server
Navigate to the project root directory and run:
```bash
py -m mkdocs serve
```
*Or, if `py` is not configured:*
```bash
mkdocs serve
```

Open your browser and navigate to **`http://127.0.0.1:8000`** to view the live study site.

---

## 📁 Repository Structure

```text
├── docs/
│   ├── DP-700/                 # Exam Objectives & Study Modules
│   │   ├── Helper-Topic/       # Comparison charts & core fundamentals
│   │   ├── Implement Data Warehouse/
│   │   └── Manage Fabric Environment/
│   ├── assets/                 # Icons, logo, and images
│   ├── stylesheets/
│   │   └── extra.css           # Premium minimalist custom styles
│   └── index.md                # Homepage / Syllabus index
├── mkdocs.yml                  # MkDocs main configuration
└── README.md                   # This project overview
```

---

## 🎨 Design System Details

- **Distraction-Free Layout**: Hides the left navigation sidebar globally to keep focus purely on reading.
- **Glassmorphism Header**: A frosted-glass header navbar that transitions smoothly.
- **Modern Typography**: Integrated with Google's *Inter* font for prose and *JetBrains Mono* for SQL/code snippets.
- **Color System**: Soft neutral primary colors with a simple slate-blue accent color for ease of reading.
- **Light & Dark Mode Support**: Automatically switches based on your OS color scheme settings, with a manual toggle button in the header.
