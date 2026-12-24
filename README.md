![Jay Pethad — Python backend and AI engineering, Pune, India](assets/horizon.svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jay-pethad-963486271/) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:jpethad9@gmail.com)

# Hi, I’m Jay Pethad

I build **Python and Django backends** in Pune, India. I’m finishing my B.Tech in Computer Science and Engineering at MIT ADT University in June 2027 and looking for **backend and software engineering internships**.

Across three internships and freelance work, I’ve built web applications, written database queries and helped deploy Django services. I also led two teams to [hackathon wins](#hackathon-wins).

[**Try Folio with sample invoices**](https://folio-invoice-extractor.onrender.com/demo/) · [**Plan a trip with Atlas**](https://atlas-travel-planner.onrender.com/) · [Experience](#experience) · [Play my games](https://jaypethad.itch.io/)

## Featured projects

### [Folio · Amazon Invoice Extractor](https://github.com/Jaypethad9/amazon_invoice_extractor)

If you correct a GST amount and upload the same invoice again, Folio keeps your correction. You can compare the values against the original document before exporting them to Excel.

I built Folio in Django to extract **17 fields per invoice** from batches of up to **25 Amazon India invoices**. It reads selectable PDF text with PyMuPDF and uses Tesseract OCR for scans and photos.

[**Explore 12 sample invoices**](https://folio-invoice-extractor.onrender.com/demo/) · [Source code](https://github.com/Jaypethad9/amazon_invoice_extractor) · [50 automated tests in GitHub Actions](https://github.com/Jaypethad9/amazon_invoice_extractor/actions/workflows/tests.yml)

[![Folio dashboard showing invoice totals, seller filters and Excel export](https://raw.githubusercontent.com/Jaypethad9/amazon_invoice_extractor/main/docs/dashboard.png)](https://folio-invoice-extractor.onrender.com/)

### [Atlas · Multi-agent AI travel planner](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner)

You can ask Atlas to “keep the hike, but let me sleep in.” LangGraph routes requests to flight, hotel, weather and budget agents. Django streams progress to the browser, and SQLite checkpoints let you revise a saved draft before approving it.

I use [GitHub Actions](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner/actions/workflows/ci.yml) to run offline regression tests, check migrations and JavaScript syntax, and build the Docker image.

[**Plan a trip**](https://atlas-travel-planner.onrender.com/) · [Source code](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner) · [How it works](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner#inside-the-planner)

[![Atlas showing a five-day trip from Mumbai to Tokyo with the first evening in Asakusa expanded](https://raw.githubusercontent.com/Jaypethad9/Multi-Agent-AI-travel-planner/main/docs/tokyo.png)](https://atlas-travel-planner.onrender.com/)

<details>
<summary>Why two days disappeared from the map</summary>

I tried planning an eight-day trip from Mumbai to Bali. The itinerary had all eight days. The map went straight from day four to day seven.

The map only showed days with a place it could locate. Now the dates you enter determine the day buttons, even when Atlas can’t place a stop.

</details>

*Both demos run on free Render instances and may take a moment to wake up. Download your Atlas itinerary before leaving because saved trips disappear when the service spins down.*

## Experience

| Role | What I worked on |
| --- | --- |
| **Backend Developer Intern · InnoBytes (Erfinden Technologies)**<br>Jun – Nov 2025 | Built five Django APIs for login, products and orders. Wrote database queries and helped test and deploy the app. |
| **Django Developer Intern · The Breakout Hunt**<br>Jan – Mar 2025 | Implemented Django features with senior developers, documented changes and tracked release dates. |
| **Freelance Developer · Upwork**<br>Dec 2023 – Oct 2024 | Worked with clients to define requirements, agree on milestones and hand over completed projects. |
| **Web Development Intern · Cyber Sanskar**<br>Jun – Sep 2023 | Worked with designers and backend developers on web features and shared progress with partner teams. |

## Hackathon wins

Both were two-day competitions at Vidyalankar Polytechnic. I led each team and worked on the Django and MySQL backend.

- **Winner · Vidyalankar Hackathon 2024** — Our five-person team built an e-commerce site for overseas customers with product categories and live order-status tracking.
- **First prize · Industrial Hackathon 2023** — Our six-person team built a ship parts dealership site that displayed inventory, logged user activity and retrieved product details from an external website.

## Technical skills

- **Backend and databases** · Python, Django, REST APIs, SQL, PostgreSQL, MySQL, SQLite
- **AI and document processing** · LangGraph, MCP, PyMuPDF, Tesseract OCR, OpenPyXL
- **Testing and deployment** · Django tests, GitHub Actions, Docker, Render, Git, Postman
- **Other languages and tools** · JavaScript, Java, C, C++, C#, Unity

## More projects

### [Game portfolio · Five playable browser games](https://github.com/Jaypethad9/game-portfolio)

I made these in Unity with C#. If you only try one, start with my [nine-level platformer](https://jaypethad.itch.io/platformer-game). The first jump takes you over a saw, past a cherry and straight toward an enemy.

[![Play the platformer — a jump over a saw in the first level](https://raw.githubusercontent.com/Jaypethad9/game-portfolio/HEAD/screenshots/platformer.png)](https://jaypethad.itch.io/platformer-game)

[Top Down Driver](https://jaypethad.itch.io/top-down-driver) · [Snowboarder](https://jaypethad.itch.io/snowboarder-game) · [Chess](https://jaypethad.itch.io/chess-game) · [Quiz-I-Cool](https://jaypethad.itch.io/quiz-game)

- [Commission Zero](https://github.com/Jaypethad9/Commission_Zero) — A service marketplace with customer and provider dashboards, approval flows and chat. [Related repository](https://github.com/Jaypethad9/comissionzeroo)
- [Non-Veg Mart](https://github.com/Jaypethad9/Non-veg-mart) — Django e-commerce project.
- [PixelPros](https://github.com/Jaypethad9/PixelPros) · [Panel Tech](https://github.com/Jaypethad9/Panel-tech) — Team hackathon work, Django interfaces and an object detection notebook.

<details>
<summary>Earlier experiments and setup files</summary>

[Django projects](https://github.com/Jaypethad9/Django-projects) · [Hackathon 2024 dependencies](https://github.com/Jaypethad9/Hackathon-2024)

</details>

<details>
<summary><strong>Academic &amp; technical assignments (4)</strong></summary>

- [College Rulebook Q&A](https://github.com/Jaypethad9/Gen-Ai-Project) — Python · FAISS · Sentence Transformers · Gemini. Students can upload a handbook and ask questions in plain English. The app retrieves three relevant passages, shows the source text and page numbers, and tells the student when the handbook doesn’t support an answer.
- [Healthcare API](https://github.com/Jaypethad9/WhatBytes-Internship-Assignment) — Django REST Framework, PostgreSQL and JWT authentication for patient records, doctors and assignments.
- [Shipping box selection](https://github.com/Jaypethad9/django-box-selection-system) — Recommends the lowest-cost suitable box using dimensions, rotation and weight limits.
- [HealthRx webhook assignment](https://github.com/Jaypethad9/healthrx-webhook-assignment) — Java and Spring Boot project.

</details>

## Education

**B.Tech in Computer Science and Engineering** · MIT ADT University, Pune · 2024 – June 2027 (expected)  
**Diploma in Computer Engineering** · Vidyalankar Polytechnic, Mumbai · 2021–2024

---

[Email me](mailto:jpethad9@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/jay-pethad-963486271/).
