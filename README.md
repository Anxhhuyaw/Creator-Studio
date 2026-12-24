# Creator Studio.

**Creator Studio.** is a Windows desktop app built with Python, CustomTkinter, Playwright, and the **Gemini API** (`gemini-3.5-flash-lite`) that fetches public Instagram creator profiles, analyzes them with AI, and automatically fills (and optionally batch-submits) creator forms on **CreatorsPedia** (`creatorspedia.com/creators/create`).

---

## Features

- **2-Screen Editorial UI** — Opens with a Gemini API Key setup screen (saved locally to `ig_analyzer_config.json`), followed by the full-screen analyzer panel.
- **Dark & Light Mode Toggle** — Switch instantly between Obsidian Gold (Dark) and Ivory Gold (Light) themes.
- **Fast Instagram Profile Fetch** — Pulls Full Name, Followers, Following, Posts, Biography, External Link, Email (outputs `Not found` if missing), and Phone number from any Instagram handle or profile URL.
- **Smart Gemini AI Analysis** — Predicts the creator's real **Full Name** (from Bio, Display Name, and Handle), **Gender**, **State/City**, **Macro Category**, **Sub-categories / Niches**, and **Languages**.
- **Single-Click `Add to Chrome`** — Connects to Chrome via remote debugging port `9222` (or launches it automatically with `C:\chrome_debug_profile`), pastes all details into `creatorspedia.com/creators/create`, selects dropdowns, and clicks matching Sub-category and Language chips.
- **`Add Work Excel File` Batch Mode** — Load any `.xlsx`, `.xls`, or `.csv` file. Automatically detects the Instagram handle/username column, shows a quick preview confirmation, fetches and analyzes each creator one by one, fills Chrome, clicks **Add creator**, and moves straight to the next account (with a **Stop Batch** button).
- **Copy JSON & Clear** — Copy the analyzed profile as clean JSON to your clipboard at any time.

---

## Requirements

- **Windows 10 / 11**
- **Python 3.10+**
- **Google Chrome**
- A **Gemini API Key** from [Google AI Studio](https://aistudio.google.com/)

---

## Installation & Setup (From Source)

1. **Clone or download** this repository and open the folder in VS Code.

2. **Install Python dependencies:**
   ```powershell
   python -m pip install customtkinter instaloader google-genai pandas openpyxl playwright pillow
