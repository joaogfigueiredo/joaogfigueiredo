<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:06b6d4&height=200&section=header&text=João%20Guilherme%20Figueiredo&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Full%20Stack%20Developer%20%7C%20Software%20Engineering&descSize=18&descAlignY=58" width="100%" alt="Header banner"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00E5FF&center=true&vCenter=true&width=640&lines=Full+Stack+Developer+%40+LG+CNS;React+%2B+Node.js+%2B+TypeScript+%2B+Python;Learning+every+day%2C+one+commit+at+a+time;CS+Student+%40+FIAP+%E2%80%94+working+and+studying+full+time" alt="Typing SVG" /></a>

<p>
  <a href="mailto:joaogfigueiredocontato@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-0D1117?style=for-the-badge&labelColor=0D1117&logo=gmail&logoColor=00E5FF" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/jo%C3%A3o-guilherme-figueiredo-775918267"><img src="https://img.shields.io/badge/LinkedIn-Connect-0D1117?style=for-the-badge&labelColor=0D1117&logo=linkedin&logoColor=00E5FF" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/São%20Paulo-Brazil-0D1117?style=for-the-badge&labelColor=0D1117&logo=googlemaps&logoColor=00E5FF" alt="Location"/>
  <img src="https://img.shields.io/badge/Open%20to-Opportunities-00E5FF?style=for-the-badge&labelColor=0D1117" alt="Open to opportunities"/>
</p>

</div>

---

## About

> **Computer Science student at FIAP (2nd semester) and Full Stack Developer at LG CNS** — working on data models, APIs, internal platforms and e-commerce solutions.

I balance a full-time job with university, and that has taught me consistency more than anything else. When I don't know something, I study it until I do — at night, on weekends, through trial and error. My personal projects came from that effort: building complete systems end to end, getting stuck, debugging and starting again until they worked.

- **Now** — Full Stack Developer @ **LG CNS**
- **Studying** — B.Sc. Computer Science @ **FIAP** (expected Dec/2029)
- **Focus** — Software architecture, API design, data modeling and clean, maintainable code
- **Languages** — Portuguese · English · Spanish

---

## Featured Projects

### Kortex — Personal Organization Platform

> *A full stack organization app I built to manage my own routine of work and studies.*

<p>
  <img src="https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&labelColor=0D1117&logo=typescript&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Node.js-0D1117?style=flat-square&labelColor=0D1117&logo=nodedotjs&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/React-0D1117?style=flat-square&labelColor=0D1117&logo=react&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&labelColor=0D1117&logo=python&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Pandas-0D1117?style=flat-square&labelColor=0D1117&logo=pandas&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/MySQL-0D1117?style=flat-square&labelColor=0D1117&logo=mysql&logoColor=00E5FF"/>
</p>

**The problem:** most organization tools are passive lists. Kortex treats personal organization as a data problem — capturing tasks, routines and goals, then turning that history into actionable insight.

**Architecture & engineering highlights**

| Layer | What it does | Key decisions |
|---|---|---|
| **Front-end** — React + TypeScript | SPA with dashboards, task and goal management | Component-driven UI, typed API contracts shared with the back-end |
| **Back-end** — Node.js + TypeScript | REST API handling auth, business rules and persistence | Layered architecture (routes → controllers → services → repositories), input validation at the edge, centralized error handling |
| **Data** — MySQL | Normalized relational schema for users, tasks, categories and activity history | Foreign keys and indexes designed around the most frequent queries |
| **Analytics** — Python + Pandas | Productivity analysis over historical activity | Decoupled service that reads from the database and exposes results to the API — analytics evolve without touching core logic |

**What I learned:** this was my first system built entirely on my own, from the database to the interface. It took many rewrites and a lot of debugging, but it taught me how each layer depends on the others.

---

### Geekcode — Software Engineering Training Platform

> *A local study platform I built to organize my own path through software architecture and design patterns.*

<p>
  <img src="https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&labelColor=0D1117&logo=typescript&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Node.js-0D1117?style=flat-square&labelColor=0D1117&logo=nodedotjs&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/React-0D1117?style=flat-square&labelColor=0D1117&logo=react&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&labelColor=0D1117&logo=python&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Pandas-0D1117?style=flat-square&labelColor=0D1117&logo=pandas&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/MySQL-0D1117?style=flat-square&labelColor=0D1117&logo=mysql&logoColor=00E5FF"/>
</p>

**The problem:** there is plenty of beginner content, but very little guided material for the jump to **intermediate and advanced engineering** — architecture, design patterns, SOLID, clean code and system design. Geekcode fills that gap with a local, roadmap-based learning platform.

**Architecture & engineering highlights**

| Layer | What it does | Key decisions |
|---|---|---|
| **Front-end** — React + TypeScript | Interactive roadmap, modules and progress tracking | Roadmap rendered from data, so new tracks are added without UI changes |
| **Back-end** — Node.js + TypeScript | API for content, roadmap structure and user progress | Modular domain organization (content, roadmap, progress) for clear boundaries and easier extension |
| **Data** — MySQL | Relational model for tracks, modules, prerequisites and completion | Prerequisite relationships modeled explicitly to drive roadmap ordering |
| **Analytics** — Python + Pandas | Learning-progress analysis | Identifies where learners stall so content can be prioritized |

**What I learned:** to build it, I had to study the same concepts it covers. Many of them I only really understood after applying them in the project's own code.

---

## Experience

### **LG CNS** — Full Stack Developer
`Dec 2026 – Present` · São Paulo, Brazil

- Build **internal software and e-commerce platforms** applying software engineering best practices.
- **Analyze and model data**, designing the database structures that support production applications.
- Develop and integrate **APIs**, ensuring reliable communication between systems, front-end and back-end.

### **ULTRAFIT** — IT Support & Development Assistant
`Jun 2026 – Dec 2026`

- Supported internal systems, diagnosing and resolving technical issues.
- Contributed directly to **code structuring** and development of projects integrated into the company website.
- Bridged operational needs and technical solutions for the technology team.

---

## Tech Stack

**Front-end**

<p>
  <img src="https://img.shields.io/badge/React-0D1117?style=for-the-badge&labelColor=0D1117&logo=react&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&labelColor=0D1117&logo=typescript&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/JavaScript-0D1117?style=for-the-badge&labelColor=0D1117&logo=javascript&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/HTML5-0D1117?style=for-the-badge&labelColor=0D1117&logo=html5&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/CSS3-0D1117?style=for-the-badge&labelColor=0D1117&logo=css3&logoColor=00E5FF"/>
</p>

**Back-end**

<p>
  <img src="https://img.shields.io/badge/Node.js-0D1117?style=for-the-badge&labelColor=0D1117&logo=nodedotjs&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&labelColor=0D1117&logo=typescript&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Python-0D1117?style=for-the-badge&labelColor=0D1117&logo=python&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/PHP-0D1117?style=for-the-badge&labelColor=0D1117&logo=php&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/C-0D1117?style=for-the-badge&labelColor=0D1117&logo=c&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&labelColor=0D1117&logo=docker&logoColor=00E5FF"/>
</p>

**Data**

<p>
  <img src="https://img.shields.io/badge/SQL-0D1117?style=for-the-badge&labelColor=0D1117&logo=databricks&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/MySQL-0D1117?style=for-the-badge&labelColor=0D1117&logo=mysql&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/MongoDB-0D1117?style=for-the-badge&labelColor=0D1117&logo=mongodb&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Pandas-0D1117?style=for-the-badge&labelColor=0D1117&logo=pandas&logoColor=00E5FF"/>
</p>

**Tools & Methodologies**

<p>
  <img src="https://img.shields.io/badge/Git-0D1117?style=for-the-badge&labelColor=0D1117&logo=git&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/VS%20Code-0D1117?style=for-the-badge&labelColor=0D1117&logo=visualstudiocode&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Scrum-0D1117?style=for-the-badge&labelColor=0D1117&logo=scrumalliance&logoColor=00E5FF"/>
  <img src="https://img.shields.io/badge/Kanban-0D1117?style=for-the-badge&labelColor=0D1117&logo=trello&logoColor=00E5FF"/>
</p>

---

## Education & Languages

<table>
<tr>
<td valign="top" width="50%">

**FIAP** — Faculdade de Informática e Administração Paulista
B.Sc. in Computer Science
`2nd semester · Expected Dec 2029`

</td>
<td valign="top" width="50%">

**Languages**

<img src="https://img.shields.io/badge/Portuguese-Native-00E5FF?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/English-Advanced-00E5FF?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/Spanish-Intermediate-00E5FF?style=flat-square&labelColor=0D1117"/>

</td>
</tr>
</table>

---

## GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=joaogfigueiredo&show_icons=true&hide_border=true&bg_color=0D1117&title_color=00E5FF&icon_color=00E5FF&text_color=C9D1D9&include_all_commits=true&count_private=true" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=joaogfigueiredo&layout=compact&hide_border=true&bg_color=0D1117&title_color=00E5FF&text_color=C9D1D9&langs_count=8" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=joaogfigueiredo&hide_border=true&background=0D1117&ring=00E5FF&fire=FF2E97&currStreakNum=00E5FF&currStreakLabel=00E5FF&sideNums=C9D1D9&sideLabels=C9D1D9&dates=8B949E&stroke=30363D" alt="GitHub streak"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=joaogfigueiredo&hide_border=true&area=true&bg_color=0D1117&color=00E5FF&line=00E5FF&point=FF2E97&area_color=00E5FF&title_color=00E5FF" width="100%" alt="Contribution graph"/>

</div>

---

## Contact

<div align="center">

**Hiring for a Full Stack, Back-end or Software Engineering role — in Brazil or abroad?**
I'm still early in my career, and I know there is a lot to learn. What I can promise is commitment: I give my best effort every day and I don't give up when a problem gets hard.

<a href="mailto:joaogfigueiredocontato@gmail.com"><img src="https://img.shields.io/badge/Send%20me%20an%20email-0D1117?style=for-the-badge&labelColor=0D1117&logo=gmail&logoColor=00E5FF" alt="Email"/></a>
<a href="https://www.linkedin.com/in/jo%C3%A3o-guilherme-figueiredo-775918267"><img src="https://img.shields.io/badge/Message%20me%20on%20LinkedIn-0D1117?style=for-the-badge&labelColor=0D1117&logo=linkedin&logoColor=00E5FF" alt="LinkedIn"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:1e3a8a,100:0f172a&height=110&section=footer" width="100%" alt="Footer"/>

</div>
