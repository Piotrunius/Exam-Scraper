# Exam Scraper

> [!CAUTION]
> **Archived / Unmaintained:** Exam Scraper is preserved as an educational proof of concept and archive. No further updates are planned.

Exam Scraper is a Python automation script built on **Playwright** that captures exam questions, hidden Angular Material dropdown options (`mat-select`), full-page screenshots, and HTTP Archive (`.har`) traces from the *Szkoła w Chmurze* web platform, formatting the extracted data into structured files and an AI-ready Markdown prompt.

## Features

- Extracts text, images, tooltip hints, and dynamic Angular Material dropdown options (`mat-select`) using Playwright DOM interactions.
- Captures both container screenshots and full-page scroll captures (`Pelna_strona.png`) using `no_viewport` sizing.
- Archives session network traffic in `.har` format (`Zapis_ruchu_sieciowego_HAR/`).
- Handles browser exit and `Ctrl+C` signals (`TargetClosedError` cleanup) cleanly before writing final logs.
- Generates a structured `PROMPT_DLA_AI.md` file with numbered option context formatted for terminal AI CLI workflows.

## Requirements

- Linux, macOS, or Windows
- Python 3.10+
- Playwright (`playwright>=1.40.0`) and Chromium browser binaries

## Install

```bash
git clone https://github.com/Piotrunius/Exam-Scraper.git
cd Exam-Scraper
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
```

## Usage

```bash
python3 scrape_exam.py
```

1. Wait for Playwright to open Chromium and load the platform.
2. Sign in manually, enter your PIN, and open the target exam view.
3. Return to the terminal and press `Enter` to begin automated extraction.
4. Once `[>] GOTOWE!` appears, close the browser window when finished so the script saves the `.har` archive and exits cleanly.

<details>
<summary>Generated output directory layout</summary>

```text
Wyniki/<Exam_Directory>/
├── Zadanie_1/
│   ├── Tresc_zadania.txt               # Extracted task text
│   ├── Opcje_do_wyboru.txt             # Numbered options extracted from dropdowns
│   ├── Lista_rozwijana_1.png           # Expanded dropdown screenshot
│   ├── Zdjecie_1.png                   # Extracted task image
│   ├── Podpowiedz.png                  # Tooltip hint capture
│   └── Zrzut_ekranu_zadania.png        # Question container screenshot
├── Zrodlo_strony/                      # Raw HTML and plain-text page source
├── Zrzuty_ekranu_calej_strony/         # Full-page scroll captures
├── Zapis_ruchu_sieciowego_HAR/         # Recorded HAR network archive
├── PROMPT_DLA_AI.md                    # Generated AI prompt
└── INFORMACJE_O_EGZAMINIE.md           # Exam metadata summary
```

</details>

## Disclaimer

> [!WARNING]
> This software is provided **for educational and research purposes only (Proof of Concept)** on an "as-is" basis without warranty. Review the terms of service of any target platform before running automation scripts; the author assumes no responsibility for account restrictions, policy violations, or copyright issues resulting from misuse.

## License

Exam Scraper was created by [@Piotrunius](https://github.com/Piotrunius) and released under the [MIT License](LICENSE).
