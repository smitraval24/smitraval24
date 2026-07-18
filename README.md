# Hi, I'm Smit Raval 👋

**Software Engineer @ 24 and Up** | **M.S. in Computer Science, NC State University**

Building scalable full-stack products, AI-powered features, and cloud infrastructure. I focus on payments/billing correctness, event-driven backends, and AI document pipelines — with an eye for idempotency, reliability, and clean system design.

---

### 🚀 What I'm Working On

- Building billing/payments infrastructure, org & team features, and two-way integration sync (Linear/Jira) on the **Outplacer** AI career platform at **24 and Up**
- Engineering AI document pipelines (CAD/PDF extraction) and cloud-native reliability tooling with **AWS, Terraform, and ECS Fargate**
- Completed my **M.S. in Computer Science at NC State University** (GPA: 3.67/4.00)

---

### 💼 Professional Experience

**Software Engineer** @ 24 and Up · *Jun 2026 – Present* · Raleigh, NC
`Next.js` `TypeScript` `Drizzle ORM` `PostgreSQL` `Stripe` `Inngest`
- Built an exactly-once usage-metering system (reserve/settle/release counter, idempotent create-gating, $300 overage cap) across 4 async orchestrators — eliminating double-charges and fail-open billing gaps
- Shipped a multi-tenant agency invoicing platform on Stripe Connect Standard — dunning, dispute handling, Stripe Tax, and nightly reconciliation across 14 Stripe webhook event types
- Launched org/team billing (per-seat plans, owner dashboard) and a sales access-code system via a zero-downtime additive migration behind a fail-closed feature flag
- Developed a provider-agnostic two-way integration sync (Linear live, Jira-ready) with 3 MCP tools and poll-until-landed confirmation, behind a LaunchDarkly gate with Sentry metrics

**Software Engineer Intern** @ 24 and Up · *Sept 2025 – May 2026* · Raleigh, NC
`Next.js` `TypeScript` `PostgreSQL` `Prisma ORM` `FastAPI` `Inngest` `Redis`
- Designed and validated 122 REST endpoints across candidate, resume, and workflow services with structured test coverage, improving release reliability
- Architected 30+ event-driven Inngest workers for async resume processing, document generation, and AI inference with retry-safe, idempotent execution
- Built multi-layer caching (Redis read-through, SHA-256 deduplication, ETag/304) that cut redundant AI re-processing by ~40%
- Engineered a Python/FastAPI engine parsing CAD drawings (ezdxf) and PDF plan sets — PDF↔DXF affine alignment (NumPy) and an Anthropic AI classifier — validated by 137 Pytest cases across 28 suites

**Full Stack Developer Intern** @ Divine Infosys · *Jun 2023 – Jul 2023* · Ahmedabad, India
`MERN Stack` `REST APIs`
- Designed a tour booking application using the MERN stack with 15+ REST APIs, reducing response times by 20%
- Collaborated with an Agile team deploying RESTful APIs, reducing failures by 30% through code reviews
- Constructed a restaurant website with real-time menu sync via 3 APIs, achieving 98% uptime and a mobile-first design

**Application Developer Intern** @ Biztic Technologies · *Apr 2023 – May 2023* · Ahmedabad, India
`MERN Stack` `React Native`
- Established a MERN club-management system with booking flow, reducing backend processing time by 25%
- Launched a React Native app for iOS/Android, cutting crash rate by 40% through systematic testing
- Configured a CI/CD pipeline with a 3-developer team, accelerating deployments by 35%

**Backend Development Intern** @ Power Research & Development Consultants · *Jun 2022 – Jul 2022* · Bangalore, India
`.NET Core` `Angular` `SSMS`
- Revamped a .NET/Angular employee portal for 200+ users with role-based access, reducing unauthorized attempts by 90%
- Optimized SQL queries in SSMS, improving report-generation performance and system reliability

---

### 🎯 Featured Projects

#### [Autonomous Recovery System](https://github.com/smitraval24/hack_ncstate) — AI-Driven Self-Healing Platform · *Hackathon*
`AWS` `Terraform` `Lambda` `ECS Fargate` `RAG` `Gemini 1.5 Pro` `GitHub Actions` `Docker`
- Architected an AI-driven self-healing platform on AWS using ECS Fargate, Lambda, CloudWatch, and ALB with Terraform IaC, automating incident detection through recovery — achieving **88% faster MTTR**
- Developed a dual-Lambda architecture with a Fault Router extracting CloudWatch incident context and integrating Backboard.io RAG + Gemini 1.5 Pro for autonomous code-patch generation and repository commits
- Provisioned complete AWS infrastructure (VPC, ECS, ECR, IAM, CloudWatch) with Terraform, orchestrating blue/green Fargate deployments via a GitHub Actions CI/CD pipeline

#### [High-Availability Failover](https://github.com/smitraval24/High-Availability-Failover) — Fault-Tolerant Infrastructure Platform
`Ansible` `PostgreSQL` `Docker` `GitHub Actions` `Nginx` `systemd`
- Built an automated failover system with PostgreSQL WAL streaming replication, achieving **zero-downtime** switchover between primary and standby servers
- Engineered 17 Ansible playbooks automating deploy, failover, and failback workflows, cutting manual intervention and accelerating recovery across nodes
- Implemented health monitoring with automated failover triggers, Nginx load balancing, and a CI/CD pipeline for continuous deployment to multi-server infrastructure

---

### 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E)
![Java](https://img.shields.io/badge/Java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=flat&logo=c%2B%2B&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-%2307405e.svg?style=flat&logo=sqlite&logoColor=white)

**Frontend & Frameworks**

![Next.js](https://img.shields.io/badge/Next.js-black?style=flat&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)
![React Native](https://img.shields.io/badge/React_Native-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)
![Angular](https://img.shields.io/badge/Angular-%23DD0031.svg?style=flat&logo=angular&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-%2338B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-%23593d88.svg?style=flat&logo=redux&logoColor=white)

**Backend & APIs**

![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-%23404d59.svg?style=flat&logo=express&logoColor=%2361DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-5C2D91?style=flat&logo=.net&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=flat&logo=Prisma&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat&logo=drizzle&logoColor=black)

**Databases & Caching**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192.svg?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-%23DD0031.svg?style=flat&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-%2300f.svg?style=flat&logo=mysql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-%23039BE5.svg?style=flat&logo=firebase)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-%235835CC.svg?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-%23326ce5.svg?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-%232671E5.svg?style=flat&logo=githubactions&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-%231A1918.svg?style=flat&logo=ansible&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-%23000000.svg?style=flat&logo=vercel&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat&logo=sentry&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)

**AI, LLMs & Data**

![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=flat&logo=TensorFlow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat&logo=PyTorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-%23150458.svg?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-%23013243.svg?style=flat&logo=numpy&logoColor=white)

---

### 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=smitraval24&theme=dark&hide_border=false&include_all_commits=true&count_private=true&show_icons=true" alt="GitHub Stats" height="170"/>
  <img src="https://streak-stats.demolab.com?user=smitraval24&theme=dark&hide_border=false" alt="GitHub Streak" height="170"/>
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=smitraval24&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact" alt="Top Languages"/>
</p>

---

### 🏆 Highlights

- 🎓 M.S. in Computer Science @ NC State University (GPA: 3.67/4.00)
- 🎓 B.Tech in Computer Science with **9.53/10.00 GPA** @ Pandit Deendayal Energy University
- 💳 Built exactly-once billing/usage-metering and a multi-tenant Stripe Connect invoicing platform for an AI career platform
- 🔌 Shipped a provider-agnostic two-way Linear/Jira integration sync with MCP tooling
- 🧩 Engineered a Python/FastAPI CAD+PDF extraction engine with PDF↔DXF alignment and an AI classifier
- ☁️ Built an AWS self-healing platform achieving **88% faster MTTR** at a hackathon

---

### 📫 Let's Connect!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/smit-sunilkumar-raval-25108b1bb/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:smit24raval@gmail.com)

**💡 Open to Software Engineering opportunities!**

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=smitraval24&label=Profile%20views&color=0e75b6&style=flat" alt="Profile Views" />
</p>
