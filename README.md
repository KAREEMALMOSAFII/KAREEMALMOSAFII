<a href="https://kareemalmosafii.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Kareem Almosafi, Java backend engineer and team lead. Diagram of ChatCC routing messages from WhatsApp, Telegram and Twilio through Kafka to agents and an AI responder." src="assets/banner-light.svg" width="100%">
  </picture>
</a>

<p>
  <a href="https://kareemalmosafii.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-kareemalmosafii.github.io-2F5BEA?style=for-the-badge"></a>
  <a href="https://linkedin.com/in/kareem-almosafi-72b1b3310"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Kareem_Almosafi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:kareemalmosafi04@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-kareemalmosafi04%40gmail.com-0E1A2B?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

I build event-driven backend systems in Java and Spring Boot. At [Maids.cc](https://www.maids.cc) I'm the technical owner of **ChatCC**, the real-time platform that carries **47,000+ conversations and 186,000+ messages a day** across WhatsApp, Telegram and Twilio. I built it largely from scratch, became team lead six months in, and now lead 4 developers and 3 QA engineers while still writing production code every day.

Open to relocation.

> **The interactive version of all this is on my portfolio:** a live routing diagram, a replay of the race condition below, and a step-through of one message's path through ChatCC.
> **[kareemalmosafii.github.io](https://kareemalmosafii.github.io)**

## ChatCC in numbers

| 47,000+ | 186,000+ | ~90% | 7 |
|:--|:--|:--|:--|
| conversations a day | messages a day | less latency on delivery-status processing | engineers on my team |

## The bug I'm proudest of fixing

Twilio sends a callback for every status change, and they don't always arrive in order. When a `read` landed before its `delivered`, two threads wrote the same row and the older status won, so agents saw messages go backwards. Optimistic locking on the message record plus a Redis cache of each message's state now rejects stale callbacks in memory, before they reach MySQL. Delivery-status processing got about 90% faster.

```mermaid
sequenceDiagram
    autonumber
    participant T as Twilio
    participant A as Thread A
    participant B as Thread B
    participant R as Redis (state)
    participant DB as MySQL
    T->>A: delivered (v2)
    T->>B: read (v3)
    Note over A,B: read arrives first
    B->>R: current is v1, accept v3
    B->>DB: UPDATE status=read, version=3 WHERE version=1
    A->>R: current is v3, incoming v2
    R-->>A: stale, rejected
    Note over DB: status stays "read". No write, no lock contention.
```

## How my team ships

I introduced spec-driven development at Maids.cc. Product analysts work with an AI agent to turn each task into a spec and technical plan, and I review it before anyone writes code.

```mermaid
flowchart LR
    task[Task] --> analyst[Analyst + AI agent]
    analyst --> spec[Spec and technical plan]
    spec --> review{Tech lead review}
    review -- changes requested --> spec
    review -- approved --> dev[Development<br/>4 developers]
    dev --> qa[QA<br/>3 engineers]
    qa --> ship([Ship])
```

## What I work on

- **Real-time messaging:** Kafka, RabbitMQ and WebSockets for asynchronous, multithreaded, event-driven processing.
- **Integrations:** Twilio Conversations, Studio, Content API, Messaging API and serverless functions, plus WhatsApp and Telegram.
- **Production quality:** JUnit and Mockito tests, Grafana monitoring and logging, code review, Docker and CI/CD.
- **Team:** technical direction, mentoring, technical interviews, and bringing AI tools like Claude Code and Cursor into daily work.

## Things I've started

| | |
|:--|:--|
| **SouraPost** · founder · Apr – Dec 2026 | An AI app that turns phone photos of clothing into studio-quality product images for shops in Syria. Mobile app, website and admin dashboard. Grew to **112 merchants in three months** with pay-per-post pricing, then I exited. |
| **Erteqa** · co-founder and CEO · Aug 2025 – Nov 2026 | An omnichannel commerce platform for Syrian merchants, built by a team of three. **2nd place, Best Technical Solution at TEXPO 2026**, one of 3 finalists from 200+ projects. |

## Stack

**Backend:** Java · Spring Boot · Spring Security · Spring Data JPA · Hibernate · Node.js · REST · Microservices  
**Messaging:** Kafka · RabbitMQ · WebSockets · Twilio  
**Data:** PostgreSQL · MySQL · Redis  
**Testing and observability:** JUnit · Mockito · Grafana  
**Infrastructure:** Docker · AWS · Linux · Nginx · CI/CD · Maven · Gradle  
**Frontend, when needed:** Angular · Next.js

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white">
  <img alt="Spring Security" src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white">
  <img alt="Twilio" src="https://img.shields.io/badge/Twilio-F22F46?style=flat&logo=twilio&logoColor=white">
</p>

## Public projects

Most of my production work lives in private company repositories. These are older side projects and university work.

| Project | What it is | Built with |
|:--|:--|:--|
| [Webhook status gateway](https://github.com/KAREEMALMOSAFII/webhook-status-gateway) | Spring Boot service for provider status callbacks: signature check, idempotency, ordered updates, transactional outbox, Prometheus metrics | Java, Spring Boot, PostgreSQL |
| [Message status ordering](https://github.com/KAREEMALMOSAFII/message-status-ordering) | Out-of-order delivery-status callbacks handled with monotonic ranks and optimistic locking; tests and CI | Java |
| [Spring Boot base project](https://github.com/KAREEMALMOSAFII/springboot-base-project) | A starting point for services: JWT security, Redis caching, PayPal, email verification, Docker Compose setup | Spring Boot · Redis · PayPal |
| [Library management system](https://github.com/KAREEMALMOSAFII/library-management-system) | REST API for books, patrons and borrowing: JWT, Redis caching, AOP logging, unit tests | Spring Boot · PostgreSQL · Docker |
| [Schoolsera](https://github.com/KAREEMALMOSAFII/schoolsera) | Online-courses backend: courses, lectures, video streaming, PayPal sandbox checkout | Spring Boot · Maven |
| [Ludo with search algorithms](https://github.com/KAREEMALMOSAFII/ludo-intelligence-search-algorithms) | Console Ludo engine in Java; ExpectiMinMax computer players sketched, work in progress | Java |
| [Al-Aqsa Mosque in OpenGL](https://github.com/KAREEMALMOSAFII/al-aqsa-mosque-project-open-gl-legacy) | Walkable 3D model with collision, skyboxes, 3DS models, textures and sound | C++ · OpenGL |

## Recognition

- **TEXPO 2026:** 2nd place, Best Technical Solution (Erteqa)
- **Syrian Technocrats 2026:** 1st place, qualifying stage
- **World Robot Olympiad 2022:** national gold medal
- **DCPC 2022:** Damascus Collegiate Programming Contest finalist
- **TEDxDamascusUniversity:** organizing team, public relations and sponsorship

B.Eng. Informatics Engineering (Software Engineering), Damascus University.
