![Jay Pethad — Python backend and AI engineering, Pune, India](assets/horizon.svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jay-pethad-963486271/) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:jpethad9@gmail.com) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://www.instagram.com/pethad__jay/)

[**Try Atlas**](https://atlas-travel-planner.onrender.com/) · [**Try Folio**](https://folio-invoices-4z4m.onrender.com/) · [**Play my games**](https://jaypethad.itch.io/)

Hi, I’m Jay. I’m studying computer science at MIT ADT University in Pune and graduating in 2027. I’m looking for work in **Python backend development and AI engineering**.

I mostly write Python. I’ve also made five games in Unity, all playable in a browser.

## What I’ve been working on

### [Atlas · Multi-agent AI travel planner](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner)

I tried planning an eight-day trip from Mumbai to Bali. The itinerary had all eight days. The map went straight from day four to day seven.

The map only showed days with a place it could locate. Now the dates you enter determine the day buttons, even when Atlas can’t place a stop.

Atlas uses LangGraph to coordinate flight, hotel, weather and budget research. Django sends progress updates to the browser as each agent finishes. I save a checkpoint in SQLite so you can come back to a draft and ask for a change as small as “keep the hike, but let me sleep in.”

[![Atlas showing a five-day trip from Mumbai to Tokyo with the first evening in Asakusa expanded](https://raw.githubusercontent.com/Jaypethad9/Multi-Agent-AI-travel-planner/main/docs/tokyo.png)](https://atlas-travel-planner.onrender.com/)

[**Plan a trip**](https://atlas-travel-planner.onrender.com/) · [Source code](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner) · [How it works](https://github.com/Jaypethad9/Multi-Agent-AI-travel-planner#inside-the-planner)

*The free demo may take a moment to wake up. Download your plan before leaving, since saved trips disappear when the service spins down.*

<details>
<summary>How I evaluated an earlier version of the planner</summary>

I wrote 10 cases to track answer quality, agent selection, latency and execution failures. After debugging runtime errors and refining the scoring logic, I reran the same cases.

| Measure | First run | After changes |
| --- | ---: | ---: |
| Cases completed successfully | 2 of 10 | **10 of 10** |
| Average heuristic score | 15% | **84.9%** |

</details>

### [Folio · Amazon Invoice Extractor](https://github.com/Jaypethad9/amazon_invoice_extractor)

If you’ve already fixed a GST amount once, uploading the same invoice again shouldn’t undo your work. Folio remembers those corrections and lets you check each number against the original invoice before exporting to Excel.

It handles up to 25 Amazon India invoices at a time. I use PyMuPDF for PDFs with selectable text and Tesseract OCR for scans and photos. Folio extracts 17 fields per invoice. I run 50 automated tests through GitHub Actions.

[![Folio dashboard showing invoice totals, seller filters and Excel export](https://raw.githubusercontent.com/Jaypethad9/amazon_invoice_extractor/main/docs/dashboard.png)](https://folio-invoices-4z4m.onrender.com/demo/)

[**Explore 12 sample invoices**](https://folio-invoices-4z4m.onrender.com/demo/) · [Source code](https://github.com/Jaypethad9/amazon_invoice_extractor) · [Dashboard preview](https://github.com/Jaypethad9/amazon_invoice_extractor/blob/main/docs/dashboard.png)

*The free Render instance may take a moment to wake up.*

### [Game portfolio · Five playable browser games](https://github.com/Jaypethad9/game-portfolio)

I made these in Unity with C#. If you only try one, start with my [nine-level platformer](https://jaypethad.itch.io/platformer-game). The first jump takes you over a saw, past a cherry and straight toward an enemy.

[![Play the platformer — a jump over a saw in the first level](https://raw.githubusercontent.com/Jaypethad9/game-portfolio/HEAD/screenshots/platformer.png)](https://jaypethad.itch.io/platformer-game)

[Top Down Driver](https://jaypethad.itch.io/top-down-driver) · [Snowboarder](https://jaypethad.itch.io/snowboarder-game) · [Chess](https://jaypethad.itch.io/chess-game) · [Quiz-I-Cool](https://jaypethad.itch.io/quiz-game)

## Experience

**Backend Developer Intern · InnoBytes (Erfinden Technologies)**  
June – November 2025

I built five Django APIs for login, products and orders, worked on the database queries behind them and helped test and deploy the app.

**Django Developer Intern · The Breakout Hunt**  
January – March 2025

I worked with senior developers on Django features, documented what changed and tracked release dates.

**Freelance Developer · Upwork**  
December 2023 – October 2024

I worked directly with clients to agree on what to build, split the work into milestones and hand over the finished project.

**Web Development Intern · Cyber Sanskar**  
June – September 2023

I worked with designers and backend developers on web projects and shared progress with partner teams.

<details>
<summary>Languages and tools I’ve used</summary>

**Backend & databases**

![Python](https://img.shields.io/badge/Python-155B50?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-155B50?style=flat-square&logo=django&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-155B50?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-155B50?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-155B50?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-155B50?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-155B50?style=flat-square&logo=sqlite&logoColor=white)

**AI & data**

![LangGraph](https://img.shields.io/badge/LangGraph-57449A?style=flat-square&logo=langgraph&logoColor=white)
![LLM integrations](https://img.shields.io/badge/LLM%20integrations-57449A?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-57449A?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-57449A?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-57449A?style=flat-square&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-57449A?style=flat-square&logo=pandas&logoColor=white)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-57449A?style=flat-square)

**Other languages & game development**

![Java](https://img.shields.io/badge/Java-235780?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-235780?style=flat-square&logo=javascript&logoColor=white)
![C](https://img.shields.io/badge/C-235780?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-235780?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-235780?style=flat-square)
![Unity](https://img.shields.io/badge/Unity-235780?style=flat-square&logo=unity&logoColor=white)

**Development & API testing**

![Git](https://img.shields.io/badge/Git-374151?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-374151?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-374151?style=flat-square&logo=postman&logoColor=white)

</details>

## More projects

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

**B.Tech in Computer Science and Engineering** · MIT ADT University, Pune · 2024–2027 (expected)  
**Diploma in Computer Engineering** · Vidyalankar Polytechnic, Mumbai · 2021–2024

<details>
<summary>GitHub activity</summary>

![](https://github-readme-stats.shion.dev/api?username=Jaypethad9&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://streak-stats.demolab.com/?user=Jaypethad9&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=Jaypethad9&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

</details>

---

[Email me](mailto:jpethad9@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/jay-pethad-963486271/).
