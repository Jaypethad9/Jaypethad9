![Jay Pethad — Python backend and AI engineering, Pune, India](assets/horizon.svg)

[**LinkedIn**](https://www.linkedin.com/in/jay-pethad-963486271/) · [**Email me**](mailto:jpethad9@gmail.com) · [**Try Folio**](https://folio-invoices-4z4m.onrender.com/demo/) · [**Play my games**](https://jaypethad.itch.io/)

I’m Jay, a computer science student at **MIT ADT University** in Pune, graduating in **2027**. I’m looking for opportunities in **Python backend development and AI engineering**.

I like building software people can check for themselves. My invoice app puts extracted totals beside the original document. My college handbook assistant shows the page behind each answer. For my travel planner, I built an evaluation suite to see where the agents were getting stuck.

## Selected work

### Multi-agent AI travel planner

**Python · LangGraph · MCP · PostgreSQL**/Source not yet public

What happens when a flight fits the budget but conflicts with the itinerary? I built a supervisor that routes requests between flight, hotel, budget, weather and itinerary agents. It asks for missing details and coordinates changes when constraints conflict.

I wrote 10 evaluation cases to track answer quality, agent selection, latency and execution failures. After debugging runtime errors and refining the evaluation logic, I recorded these results on that suite.

| Measure | First run | Latest run |
| --- | ---: | ---: |
| Cases that completed successfully | 2 of 10 | **10 of 10** |
| Average heuristic score | 15% | **84.9%** |

### [Folio · Amazon Invoice Extractor](https://github.com/Jaypethad9/amazon_invoice_extractor)

**Django · PyMuPDF · Tesseract OCR · JavaScript · SQLite**

I built Folio to turn a folder of Amazon India invoices into one Excel workbook. It reads embedded PDF text directly and uses OCR for photos and scans. Users can check GST amounts against the original, compare duplicates and keep their corrections when they upload the same invoice again.

- Extracts **17 invoice fields** and accepts batches of up to **25 files**.
- Starts image recognition in the browser and lets Django validate results before repeating OCR.
- Includes **50 automated tests** with GitHub Actions.

[**Explore 12 sample invoices**](https://folio-invoices-4z4m.onrender.com/demo/) · [Source code](https://github.com/Jaypethad9/amazon_invoice_extractor) · [Dashboard preview](https://github.com/Jaypethad9/amazon_invoice_extractor/blob/main/docs/dashboard.png)

*The free Render instance may take a moment to wake up.*

### [College Rulebook Q&A](https://github.com/Jaypethad9/Gen-Ai-Project)

**Python · FAISS · Sentence Transformers · Gemini**

Students can upload a handbook and ask questions in plain English. The app retrieves three relevant passages, shows the source text and page numbers, and tells the student when the handbook doesn’t support an answer.

### [Five playable browser games](https://github.com/Jaypethad9/game-portfolio)

**Unity · C#**/[Play on itch.io](https://jaypethad.itch.io/)

Start with my [nine-level platformer](https://jaypethad.itch.io/platformer-game). The first jump takes you over a saw, past a cherry and straight toward an enemy.

[![Play the platformer — a jump over a saw in the first level](https://raw.githubusercontent.com/Jaypethad9/game-portfolio/HEAD/screenshots/platformer.png)](https://jaypethad.itch.io/platformer-game)

[Top Down Driver](https://jaypethad.itch.io/top-down-driver) · [Snowboarder](https://jaypethad.itch.io/snowboarder-game) · [Chess](https://jaypethad.itch.io/chess-game) · [Quiz-I-Cool](https://jaypethad.itch.io/quiz-game)

## Experience

**Backend Developer Intern · InnoBytes (Erfinden Technologies)**  
June – November 2025

Built five Django APIs for login, products and orders. I worked on database models and queries, tested features before release and helped deploy the application.

**Django Developer Intern · The Breakout Hunt**  
January – March 2025

Worked with senior developers to turn stakeholder requirements into Django features, document changes and track delivery dates.

**Freelance Developer · Upwork**  
December 2023 – October 2024

Scoped client projects, planned milestones and managed delivery and communication from requirements through handoff.

**Web Development Intern · Cyber Sanskar**  
June – September 2023

Worked with designers and backend developers on web projects and shared progress with partner teams.

## More projects

**Backend systems**

- [Healthcare API](https://github.com/Jaypethad9/WhatBytes-Internship-Assignment) — Django REST Framework, PostgreSQL and JWT authentication for patient records, doctors and assignments.
- [Shipping box selection](https://github.com/Jaypethad9/django-box-selection-system) — Recommends the lowest-cost suitable box using dimensions, rotation and weight limits.
- [HealthRx webhook assignment](https://github.com/Jaypethad9/healthrx-webhook-assignment) — Java and Spring Boot project.

**Web apps and team projects**

- [Commission Zero](https://github.com/Jaypethad9/Commission_Zero) — A service marketplace with customer and provider dashboards, approval flows and chat. [Related repository](https://github.com/Jaypethad9/comissionzeroo)
- [Non-Veg Mart](https://github.com/Jaypethad9/Non-veg-mart) — Django e-commerce project.
- [PixelPros](https://github.com/Jaypethad9/PixelPros) · [Panel Tech](https://github.com/Jaypethad9/Panel-tech) — Team hackathon work, Django interfaces and an object detection notebook.

<details>
<summary>Earlier experiments and setup files</summary>

[Django projects](https://github.com/Jaypethad9/Django-projects) · [Hackathon 2024 dependencies](https://github.com/Jaypethad9/Hackathon-2024)

</details>

## Education

**B.Tech in Computer Science and Engineering** · MIT ADT University, Pune · 2024–2027 (expected)  
**Diploma in Computer Engineering** · Vidyalankar Polytechnic, Mumbai · 2021–2024

---

**Interested in working together?** [Email me](mailto:jpethad9@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/jay-pethad-963486271/).
