![Jay Pethad — Python backend and AI engineering, Pune, India](assets/horizon.svg)

[**LinkedIn**](https://www.linkedin.com/in/jay-pethad-963486271/) · [**Email me**](mailto:jpethad9@gmail.com) · [**Try Folio**](https://folio-invoices-4z4m.onrender.com/demo/) · [**Play my games**](https://jaypethad.itch.io/)

I’m Jay, a computer science student at **MIT ADT University** in Pune, graduating in **2027**. I’m looking for opportunities in **Python backend development and AI engineering**.

I like building software people can check for themselves. My invoice app puts extracted totals beside the original document. For my travel planner, I built an evaluation suite to see where the agents were getting stuck.

## 🌐 Socials
[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://www.instagram.com/pethad__jay/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jay-pethad-963486271/) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:jpethad9@gmail.com)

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

[![Folio dashboard showing invoice totals, seller filters and Excel export](https://raw.githubusercontent.com/Jaypethad9/amazon_invoice_extractor/main/docs/dashboard.png)](https://folio-invoices-4z4m.onrender.com/demo/)

[**Explore 12 sample invoices**](https://folio-invoices-4z4m.onrender.com/demo/) · [Source code](https://github.com/Jaypethad9/amazon_invoice_extractor) · [Dashboard preview](https://github.com/Jaypethad9/amazon_invoice_extractor/blob/main/docs/dashboard.png)

*The free Render instance may take a moment to wake up.*

### [Five playable browser games](https://github.com/Jaypethad9/game-portfolio)

**Unity · C#**/[Play on itch.io](https://jaypethad.itch.io/)

Start with my [nine-level platformer](https://jaypethad.itch.io/platformer-game). The first jump takes you over a saw, past a cherry and straight toward an enemy.

[![Play the platformer — a jump over a saw in the first level](https://raw.githubusercontent.com/Jaypethad9/game-portfolio/HEAD/screenshots/platformer.png)](https://jaypethad.itch.io/platformer-game)

[Top Down Driver](https://jaypethad.itch.io/top-down-driver) · [Snowboarder](https://jaypethad.itch.io/snowboarder-game) · [Chess](https://jaypethad.itch.io/chess-game) · [Quiz-I-Cool](https://jaypethad.itch.io/quiz-game)

## 💻 Tech Stack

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

- [HealthRx webhook assignment](https://github.com/Jaypethad9/healthrx-webhook-assignment) — Java and Spring Boot project.

**Web apps and team projects**

- [Commission Zero](https://github.com/Jaypethad9/Commission_Zero) — A service marketplace with customer and provider dashboards, approval flows and chat. [Related repository](https://github.com/Jaypethad9/comissionzeroo)
- [Non-Veg Mart](https://github.com/Jaypethad9/Non-veg-mart) — Django e-commerce project.
- [PixelPros](https://github.com/Jaypethad9/PixelPros) · [Panel Tech](https://github.com/Jaypethad9/Panel-tech) — Team hackathon work, Django interfaces and an object detection notebook.

<details>
<summary>Earlier experiments and setup files</summary>

[Django projects](https://github.com/Jaypethad9/Django-projects) · [Hackathon 2024 dependencies](https://github.com/Jaypethad9/Hackathon-2024)

</details>

## Academic & Technical Assignments

- [College Rulebook Q&A](https://github.com/Jaypethad9/Gen-Ai-Project) — Python · FAISS · Sentence Transformers · Gemini. Students can upload a handbook and ask questions in plain English. The app retrieves three relevant passages, shows the source text and page numbers, and tells the student when the handbook doesn’t support an answer.
- [Healthcare API](https://github.com/Jaypethad9/WhatBytes-Internship-Assignment) — Django REST Framework, PostgreSQL and JWT authentication for patient records, doctors and assignments.
- [Shipping box selection](https://github.com/Jaypethad9/django-box-selection-system) — Recommends the lowest-cost suitable box using dimensions, rotation and weight limits.

## Education

**B.Tech in Computer Science and Engineering** · MIT ADT University, Pune · 2024–2027 (expected)  
**Diploma in Computer Engineering** · Vidyalankar Polytechnic, Mumbai · 2021–2024

## 📊 GitHub Stats
![](https://github-readme-stats.shion.dev/api?username=Jaypethad9&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://streak-stats.demolab.com/?user=Jaypethad9&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=Jaypethad9&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

---

**Interested in working together?** [Email me](mailto:jpethad9@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/jay-pethad-963486271/).
