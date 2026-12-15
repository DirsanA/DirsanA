<!-- ============================== HEADER ============================== -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0F172A,50:1D4ED8,100:06B6D4&text=Dirsan%20Antehun&fontColor=ffffff&fontSize=56&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20Full-Stack%20%C2%B7%20Backend%20Systems&descAlignY=58&descSize=20&animation=fadeIn" alt="Dirsan Antehun – Software Engineer" />

<a href="https://github.com/DirsanA">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=Multi-tenant+platforms+%7C+Payments+%7C+RBAC+%7C+Hardware+integration;Full-Stack+Engineer+%C2%B7+Next.js+%C2%B7+Node.js+%C2%B7+Spring+Boot;Shipped+a+live+product+serving+90%2B+users+daily;B.Sc.+Software+Engineering+%C2%B7+Addis+Ababa%2C+Ethiopia" alt="Typing animation" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://dirsan-antehun-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dirsan-antehun-44aa1b344/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dirsanantehun739@gmail.com)
[![Open to Work](https://img.shields.io/badge/Open_to-Opportunities-22C55E?style=for-the-badge&logo=githubsponsors&logoColor=white)](mailto:dirsanantehun739@gmail.com)

</div>

<br/>

## 👋 About

I'm a **Software Engineering graduate (Wolkite University)** with hands-on full-stack experience from **two software development roles, client work, and four end-to-end projects**. I build production-oriented web applications with **React, Next.js, TypeScript, Node.js, and MongoDB / PostgreSQL**, with deep experience in **payment gateway integrations (Chapa), national ID API integrations (Fayda), OTP and email workflows, JWT authentication, and role-based authorization**.

I've delivered a **live Telegram service used by 90+ people daily** and built a **gym system that connects software with physical access-control hardware**.

<table>
<tr>
<td width="50%" valign="top">

### 🎯 Core Focus
- Full-Stack Engineering (Next.js · Node.js · Spring Boot)
- REST API design & system integration
- Secure auth, RBAC & payment flows
- Clean architecture & testing

</td>
<td width="50%" valign="top">

### 🌱 Currently Exploring
- Advanced **Spring Boot** & **microservices** (Eureka, Spring Cloud, Feign)
- Software architecture at scale
- **AI / ML** fundamentals and applications
- CI/CD and production-grade delivery

</td>
</tr>
</table>

---

## 📌 Featured Projects

### 🚗 Auto Rent: Multi-Tenant Car Rental Platform
> A rental marketplace supporting **traditional rental companies and peer-to-peer (P2P) owners** on one platform. Renters discover vehicles, book, and pay online.

| | |
|:--|:--|
| **Role** | Full-Stack Developer · University Team Project |
| **Stack** | `Next.js` `TypeScript` `Node.js` `Express.js` `MongoDB` `Mongoose` `CASL` `Chapa` `Cloudinary` |

- 🏢 **Multi-role, multi-provider architecture:** separate workflows for **renters, peer vehicle owners, rental companies, and administrators**.
- 🔐 **Authentication, authorization & RBAC** implemented with **CASL** for fine-grained, permission-based access.
- 📅 **Availability and booking engine** that prevents double-booking of unavailable vehicles.
- 🤝 **P2P rentals:** owners list their own vehicles and renters book them directly.
- 💳 **Chapa payment gateway** integrated for online payments and transaction processing.
- 💬 **Built-in communication** between renters and vehicle providers.
- 🔎 Vehicle **listing, search, booking, and rental management**, with images handled through **Cloudinary**.

<details>
<summary><b>🧭 View high-level architecture</b></summary>

<br/>

```mermaid
flowchart LR
    R[👤 Renter] --> FE
    O[🚙 P2P Owner] --> FE
    C[🏢 Rental Company] --> FE
    A[🛡️ Admin] --> FE

    FE[⚛️ Next.js + TypeScript] --> API[🟢 Express API]
    API --> AUTH{🔐 CASL<br/>Role-Based Access}
    AUTH --> BOOK[📅 Booking & Availability]
    AUTH --> LIST[🚗 Listings & Search]
    AUTH --> CHAT[💬 Renter ↔ Provider Chat]
    BOOK --> PAY[💳 Chapa Payments]
    BOOK --> DB[(🍃 MongoDB)]
    LIST --> DB
    LIST --> IMG[🖼️ Cloudinary]
    CHAT --> DB

    style AUTH fill:#1D4ED8,color:#fff,stroke:#38BDF8
    style DB fill:#0F172A,color:#fff,stroke:#38BDF8
    style PAY fill:#15803D,color:#fff,stroke:#86EFAC
```

</details>

<br/>

### 🪪 Fayda National ID Verification & Automated Card Generation Bot
> A **live, revenue-generating Telegram bot serving 90+ users daily.**

- 🔄 **Dual workflows:** verified identity retrieval via the **Fayda API** with OTP-based verification, *or* data extraction from user-uploaded **PDFs**.
- 🎨 Generates formatted, downloadable ID cards with **multiple selectable templates** (Classic, Modern Blue, Minimal).
- 💰 **Monetization model** with user balance management and administrative controls.
- 🛠️ **Stack:** `Next.js` `TypeScript` `Telegram Bot API` `Fayda API` `MongoDB` `PDF Parsing` `OTP`

<br/>

### 🏋️ Smart Gym Management & Hardware-Based Access Control
> A full-stack platform connecting **member self-service, online payments, and physical scanner hardware** in one system.

- 🔑 Member registration, **email OTP verification**, profile management, and **digital access cards**.
- 💳 **Chapa** payments with membership validity tracking and **renewal alerts** for expired memberships.
- 📟 **QR code generation + hardware scanner integration** that validates membership status on every scan.
- 📊 **Admin dashboard** for members, memberships, payments, and attendance, secured with **JWT**.
- 🛠️ **Stack:** `Next.js` `TypeScript` `Tailwind CSS` `Node.js` `Express` `MongoDB` `Chapa` `Nodemailer` `Brevo SMTP`

<br/>

### 🏥 Digital Healthcare & Appointment Management System
> Client project for **Alyah Software Development PLC**, connecting patients, doctors, and pharmacy services.

- 🩺 Specialist **appointment booking** with doctor filtering based on each specialist's available time slots.
- ✅ **Doctor verification** and administrative monitoring features.
- 💊 Integrated **patient data management and pharmacy coordination** stored in **PostgreSQL**.
- 🛠️ **Stack:** `React` `Node.js` `Tailwind CSS` `PostgreSQL` `JWT` `Zustand` `Nodemailer` `Brevo SMTP`

<div align="center">

[![View All Projects](https://img.shields.io/badge/View_All_Projects-Portfolio-1D4ED8?style=for-the-badge&logo=vercel&logoColor=white)](https://dirsan-antehun-portfolio.vercel.app/)
[![Repositories](https://img.shields.io/badge/Explore-Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DirsanA?tab=repositories)

</div>

---

## 🚀 Engineering Highlights

| Impact | What I Built |
|:--|:--|
| 📈 **90+ daily users** | A live, revenue-generating **Telegram bot** automating Fayda ID card generation. |
| 🚗 **Multi-role marketplace** | A car rental platform serving **companies, P2P owners, renters, and admins** with CASL-based RBAC. |
| 🏋️ **Software meets hardware** | QR-based **access control** validated by a physical scanner on every entry. |
| 💳 **Payments in production flows** | **Chapa** integrated across two platforms for bookings and memberships. |
| 🎓 **Community leadership** | Co-founder & instructor at **We Code Association**, teaching fresh students to build software. |

---

## 🧰 Tech Stack

<div align="center">

| Domain | Technologies |
|:--|:--|
| **Languages** | ![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-433E38?style=flat-square) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger_/_OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black) |
| **Microservices** | ![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Eureka](https://img.shields.io/badge/Eureka-Service_Discovery-0F172A?style=flat-square) ![Feign](https://img.shields.io/badge/Feign-Client-0F172A?style=flat-square) |
| **Databases** | ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **Auth & Security** | ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![OAuth2](https://img.shields.io/badge/OAuth2-3C873A?style=flat-square) ![NextAuth](https://img.shields.io/badge/NextAuth-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![CASL](https://img.shields.io/badge/CASL-RBAC-1D4ED8?style=flat-square) ![Email OTP](https://img.shields.io/badge/Email_OTP-Verification-0F172A?style=flat-square) |
| **Integrations** | ![Chapa](https://img.shields.io/badge/Chapa-Payments-15803D?style=flat-square) ![Fayda](https://img.shields.io/badge/Fayda-API-0F172A?style=flat-square) ![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white) ![Nodemailer](https://img.shields.io/badge/Nodemailer-Brevo_SMTP-0F172A?style=flat-square) |
| **Testing** | ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white) ![Testing Library](https://img.shields.io/badge/React_Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **Tools & Deploy** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![IntelliJ](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |

</div>

**Practices:** `Agile / Scrum` · `CI/CD` · `Clean Architecture` · `DTOs` · `Exception Handling` · `REST API Design`

---

## 💼 Experience

<table>
<tr>
<td width="220" valign="top"><b>Full-Stack Developer</b><br/><sub>On-site</sub></td>
<td><b>Alyah Software Development PLC</b><br/>Built frontend and backend features for real-world business applications, including the <b>Digital Healthcare & Appointment Management System</b> (client project), working with developers across development, testing, and delivery.</td>
</tr>
<tr>
<td valign="top"><b>Frontend Developer</b><br/><sub>Remote</sub></td>
<td><b>Awura Technology</b><br/>Built responsive, user-friendly web applications with <code>React</code>, <code>Next.js</code>, <code>TypeScript</code>, and <code>Tailwind CSS</code>.</td>
</tr>
<tr>
<td valign="top"><b>Co-Founder & Instructor</b></td>
<td><b>We Code Association</b><br/>Co-founded a student programming community; teach programming concepts and guide fresh students through practical coding.</td>
</tr>
<tr>
<td valign="top"><b>Member</b></td>
<td><b>WKUCPC</b> · Wolkite University Computer Programming Club</td>
</tr>
</table>

### 🎓 Education
**B.Sc. in Software Engineering** · Wolkite University, Ethiopia

---

---

## 🤝 Let's Build Something

I'm open to **software engineering roles, collaborations, and interesting problems**, especially full-stack products, backend systems, and integrations.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://dirsan-antehun-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dirsan-antehun-44aa1b344/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dirsanantehun739@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DirsanA)

<br/>

**Engineering with purpose. Building with curiosity. Improving with every iteration.**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:06B6D4,50:1D4ED8,100:0F172A&section=footer" alt="footer" />

</div>
