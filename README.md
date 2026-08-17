<h1 align="center">
  <br>
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=1000&color=6DB33F&center=true&vCenter=true&width=500&lines=Antonio+Henrique;Backend+Developer;Java+%26+Spring+Ecosystem" alt="Typing SVG" />
</h1>

<p align="center">
  <b>Backend Developer · Java & Spring Ecosystem · Microservices</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/antonio-henrique-batista-do-nascimento-4025ab37a" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:antoniohenriquebn@hotmail.com">
    <img src="https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/TonhoDevi/distribuidora-atacadista" target="_blank">
    <img src="https://img.shields.io/badge/Featured_Project-000000?style=for-the-badge&logo=github&logoColor=white" alt="Microservices Project" />
  </a>
</p>

<br>

## 🚀 About Me

Backend Developer based in **Recife, Brazil**, specializing in the **Java/Spring ecosystem**, relational databases, and distributed systems architecture.

- 👨‍🏫 **Instructor:** Programming instructor at *Fuctura Tecnologia* (Java & Python), with over 200 students trained across 6 classes.
- 🛡️ **Production Impact:** Contributor to a live production system for BOPE shift scheduling using Java, Spring Boot, and PostgreSQL.
- 🏗️ **Core Project:** Developing **Distribuidora Atacadista**, a B2B order-management microservices architecture (Spring Cloud, Service Discovery, API Gateway, Distributed Security, Async Messaging & Observability).
- 🎓 **Education:** Studying Software Engineering at Estácio.
- 🤖 **AI Integration:** Integrating Claude API for software automation and technical educational tooling.
- 🌐 **Full-Stack Competency:** Experienced with Angular, JavaScript, and Supabase/Vercel deployments.
- 🌍 **Languages:** Native Portuguese · English (Advanced Reading/Writing/Listening, Intermediate Speaking).

---

## 🛠️ Tech Stack

<details open>
  <summary><b>Backend & Microservices (Click to expand/collapse)</b></summary>
  <br>
  
  ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
  ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
  ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
  ![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
  ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
  ![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
  ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
  ![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
  ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
</details>

<details>
  <summary><b>Testing, Infrastructure & Observability</b></summary>
  <br>

  ![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
  ![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge&logo=java&logoColor=white)
  ![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=for-the-badge&logo=docker&logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
  ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
  ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
  ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
</details>

<details>
  <summary><b>Frontend, Cloud & Game Dev</b></summary>
  <br>

  ![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
  ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
  ![Godot Engine](https://img.shields.io/badge/Godot-478CBF?style=for-the-badge&logo=godotengine&logoColor=white)
  ![Unity](https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white)
</details>

---

## 🌟 Featured Projects

### 🏬 [Distribuidora Atacadista](https://github.com/TonhoDevi/distribuidora-atacadista)
> **Spring Cloud Microservices Architecture**

A robust B2B wholesale order-management system designed with progressive architectural evolution: domain-driven services, synchronous inter-service communication (OpenFeign), service discovery (Eureka), API Gateway, JWT security, and asynchronous event messaging.

#### Service Architecture
| Service | Primary Responsibility |
| :--- | :--- |
| `auth-service` | OAuth2/JWT issuance, authentication & RBAC authorization |
| `customer-service` | Credit limits, customer profiling, purchase history |
| `product-service` | Tiered pricing engines, catalog management, stock control |
| `order-service` | Order state-machine, workflow orchestration |
| `billing-service` | Invoicing engines and payment processing integration |
| `notification-service` | Asynchronous event-driven customer alerts |

#### Key Technical Highlights
- **Database per Service:** Isolated PostgreSQL instances managed via Flyway migrations.
- **Resilience & Fault Tolerance:** Circuit Breakers & Retry mechanisms implemented via Resilience4j.
- **Observability Stack:** Distributed tracing and custom metrics piped through Micrometer, Prometheus, and Grafana.
- **Automated Testing:** Containerized integration test suites utilizing Testcontainers.

---

### 🎲 [Tatânea Temple](https://tatanea-temple.vercel.app)
> **Full-Stack Tabletop RPG Suite**

A complete web application engineered for RPG players to manage character sheets, access structured compendiums, and handle live mechanics.
- **Backend Infrastructure:** Managed PostgreSQL instance via Supabase.
- **Frontend Architecture:** Vanilla JavaScript, HTML5, and CSS3.
- **Deployment Pipeline:** Automated CI/CD flow hosted on Vercel.

---

## 📂 Other Notable Repositories

| Project | Description | Primary Stack |
| :--- | :--- | :--- |
| 🎓 **[CodeQuest](https://github.com/TonhoDevi/codequest)** | Gamified learning platform featuring XP tracks, coding streaks, and auto-graders | Kotlin · Spring Boot · PostgreSQL · Thymeleaf |
| 📚 **[Library Management System](https://github.com/TonhoDevi/SGBD---Java-v1.3)** | Layered system featuring DAOs, relational mapping, and full transactional CRUD | Java · JPA / Hibernate · PostgreSQL |
| 🛡️ **BOPE Scheduling System** | Real-world military police shift scheduling application | Java · Spring Boot · PostgreSQL |
| 📱 **Revista Bíblia 3D** | AR educational mobile game (**10k+ Downloads**, 4.2 ★ Rating on Play Store) | Unity · C# · Augmented Reality |
| 📐 **Steel Cut Plan Calculator** | Structural beam optimization calculator tailored for civil engineering workflows | JavaScript · HTML5 · CSS3 |
| 🎮 **[Tales of the Dungeon Inquisitors](https://tonhodevi.itch.io/tales-of-the-dungeos-inquisidors)** | 2D Metroidvania featuring duel combat mechanics, magic systems, and puzzles | Godot Engine · GDScript |

---

## 📊 GitHub Analytics

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=TonhoDevi&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true" alt="TonhoDevi GitHub Stats" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TonhoDevi&layout=compact&langs_count=7&theme=tokyonight" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=TonhoDevi&theme=tokyonight" alt="GitHub Streak" />
</p>

---

## 📬 Connect with Me

Open for **Remote, Hybrid, On-Site, Freelance, or Full-Time** backend engineering positions.

- **Email:** [antoniohenriquebn@hotmail.com](mailto:antoniohenriquebn@hotmail.com)
- **LinkedIn:** [linkedin.com/in/antonio-henrique-bn](https://www.linkedin.com/in/antonio-henrique-batista-do-nascimento-4025ab37a)
- **Location:** Recife, PE — Brazil
