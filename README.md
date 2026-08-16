# Hi there, I'm Ahmed Essam 👋 
### Cross-Platform Mobile Engineer (Flutter/Dart) & Full-Stack Solutions Architect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahmed%20Essam-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/)
[![Portfolio](https://img.shields.io/badge/Portfolio-indraops.com-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white)](https://indraops.com)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ahmed.essam.shaher@gmail.com)

---

### 🚀 Executive Engineering Profile

I am a **Senior Cross-Platform Mobile Engineer** and **Full-Stack Solutions Architect** with extensive experience designing, scaling, and deploying enterprise-grade mobile apps and high-concurrency backend infrastructures. As Co-Founder and Lead Developer at **Indra Ops**, I engineer automated workflow architectures and full-stack web solutions that drive business efficiency.

My core expertise centers on **Clean Architecture**, **SOLID Principles**, and resilient **State Management** (BLoC/Cubit, Riverpod) in Flutter, combined with scalable cloud backend integrations (Supabase, Firebase, Node.js, Next.js, .NET Core). I specialize in decoupling complex domain logic from presentation layers, building offline-first synchronization engines, and optimizing rendering pipelines to maintain steady 60 FPS performance.

---

### 🛠️ Tech Stack & Ecosystem

```
+-----------------------------------------------------------------------------------+
|  MOBILE SYSTEM ARCHITECTURE                                                       |
|  Flutter | Dart | BLoC / Cubit | Riverpod | Provider | GetX | Hive Local Database |
+-----------------------------------------------------------------------------------+
|  BACKEND & CLOUD PLATFORMS                                                        |
|  Node.js | Next.js | PHP | .NET Core | Supabase | Firebase | PostgreSQL | MySQL   |
+-----------------------------------------------------------------------------------+
|  DEVOPS, AUTOMATION & INFRASTRUCTURE                                             |
|  Docker | n8n Workflow Automation | GitHub Actions CI/CD | Git | Figma UI/UX |
+-----------------------------------------------------------------------------------+
```

#### 📱 Mobile Engineering
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![BLoC](https://img.shields.io/badge/BLoC%20%2F%20Cubit-40C4FF?style=for-the-badge&logo=flutter&logoColor=black)
![Riverpod](https://img.shields.io/badge/Riverpod-000000?style=for-the-badge&logo=flutter&logoColor=00D2FF)
![Provider](https://img.shields.io/badge/Provider-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=for-the-badge&logo=flutter&logoColor=white)
![Hive DB](https://img.shields.io/badge/Hive_Local_DB-FFA000?style=for-the-badge&logo=sqlite&logoColor=white)

#### 🌐 Backend & Cloud Infrastructure
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![.NET Core](https://img.shields.io/badge/.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

#### 🏗️ Architecture, DevOps & Tools
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-0D1117?style=for-the-badge&logo=diagramsdotnet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![n8n Automations](https://img.shields.io/badge/n8n_Automations-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

---

### 🏛️ System Architecture Principles

```mermaid
graph TD
    UI[Presentation Layer: UI Views & Widgets] -->|Dispatches Events| BLoC[State Management: BLoC / Cubit]
    BLoC -->|Emits States| UI
    BLoC -->|Executes| UC[Domain Layer: Use Cases & Entities]
    UC -->|Interacts with Interfaces| REPO_SPEC[Domain Layer: Repository Interfaces]
    REPO_IMPL[Data Layer: Repository Implementation] .->|Implements| REPO_SPEC
    REPO_IMPL -->|Fetches / Syncs| REMOTE[Remote Data Source: Supabase / Firebase]
    REPO_IMPL -->|Caches / Persists| LOCAL[Local Data Source: Hive Cache]
```

1. **Strict Layer Separation**: Clear boundary between UI (Presentation), Business Logic (Domain), and Data Persistence (Data).
2. **Predictable Unidirectional Data Flow**: State mutations driven exclusively through immutable events and BLoC pattern.
3. **Offline-First Synchronization**: Cache-first data retrieval powered by Hive local key-value databases with background remote sync.
4. **Automated Enterprise Pipelines**: Containerized microservices, custom n8n workflows, and robust GitHub Actions CI/CD.

---

### 📦 Featured Production Systems & Repositories

| Project Name | Architecture & State Mgmt | Key Tech Stack | Architectural Highlights | Links |
| :--- | :--- | :--- | :--- | :--- |
| **Iddita** | Clean Architecture + BLoC | Flutter, Dart, Supabase, Firebase, Hive | Production E-Commerce client featuring offline-first catalog caching, optimistic cart mutations, and atomic Checkout BLoCs. | [![Repo](https://img.shields.io/badge/Repo-Iddita-181717?style=flat-square&logo=github)](https://github.com/ahmed7git/iddita) |
| **Mohma** | Clean Architecture + Reactive Streams | Flutter, Google Maps API, Supabase, Firebase | Heavy machinery rental & fleet dispatch platform with sub-second geospatial telemetry and dynamic geofencing. | [![Repo](https://img.shields.io/badge/Repo-Mohma-181717?style=flat-square&logo=github)](https://github.com/ahmed7git/mohma) |
| **Midyaf** | Clean Architecture + State Machine | Flutter, Stripe Gateway, Supabase, FCM | On-demand food ordering system with secure Stripe Payment Sheet orchestration, Webhooks sync, and FCM live order tracking. | [![Repo](https://img.shields.io/badge/Repo-Midyaf-181717?style=flat-square&logo=github)](https://github.com/ahmed7git/midyaf) |
| **Kitchen Al-Sanabil** | Feature-Driven + GetX State | Flutter Cross-Platform, PHP, MySQL REST API | Multi-tenant recipe & commercial inventory mobile app paired with a centralized management web portal. | [![Repo](https://img.shields.io/badge/Repo-Sanabil-181717?style=flat-square&logo=github)](https://github.com/ahmed7git/kitchen-al-sanabil) |
| **Indra Agency Platform** | Modular Microservices | Next.js, Node.js, React, Docker, n8n | Corporate digital operations platform featuring dynamic SSR pages, automated CRM webhooks, and sub-100ms API response times. | [![Repo](https://img.shields.io/badge/Repo-Indra-181717?style=flat-square&logo=github)](https://github.com/ahmed7git/indra-agency-platform) |

---

### 📈 GitHub Analytics & Ecosystem Metrics

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=ahmed7git&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Ahmed's GitHub Stats" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ahmed7git&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ahmed7git&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---

### 💬 Connect & Collaborate

- **Email**: [ahmed.essam.shaher@gmail.com](mailto:ahmed.essam.shaher@gmail.com)
- **LinkedIn**: [linkedin.com/in/ahmed-essam](https://linkedin.com/in/)
- **Agency Website**: [indraops.com](https://indraops.com)
- **GitHub**: [@ahmed7git](https://github.com/ahmed7git)

---
*Built with precision, architectural rigor, and clean code.*
