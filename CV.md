# Tremell McAlpine Jr. — Curriculum Vitae

[← Back to profile](README.md)

- **GitHub:** [github.com/tre-mac](https://github.com/tre-mac)
- **LinkedIn:** [linkedin.com/in/tremell-mcalpine](https://www.linkedin.com/in/tremell-mcalpine/)
- **Email:** [tremell2mcalpine@gmail.com](mailto:tremell2mcalpine@gmail.com)

---

## Summary

DevSecOps intern and Information Technology student with hands-on experience in CI/CD automation, Django configuration management, deployment tracking, and AWS monitoring. I help keep company software available by monitoring and troubleshooting Docker environments and owning the QA promotion gate. AWS and Azure certified, seeking an entry-level DevSecOps or cloud role.

---

## Education

### George Mason University (GMU) — Fairfax, Virginia
**Bachelor of Science, Information Technology** | Concentration: Cloud Computing | College of Engineering & Computing  
Expected May 2027

**Honors:** Dean's List — Summer 2025, Summer 2026

### Virginia Community College System (VCCS)
Transfer credit, Fall 2022 – Summer 2024 | 63 credit hours accepted by GMU

<details>
<summary>Transfer courses</summary>

| Course | Title | Credits |
|---|---|---|
| ARTH 101 | Intro to Visual Arts | 3 |
| BIOL 103 | Survey of Cellular & Molecular Biology | 3 |
| BIOL 105 | Cellular Biology Lab | 1 |
| BUS 100 | Business and Society | 3 |
| CHEM 211 | General Chemistry I | 3 |
| CHEM 213 | General Chemistry Laboratory I | 1 |
| COMM 101 | Interpersonal and Group Interaction | 3 |
| ECON 104 | Macroeconomic Principles | 3 |
| ENGH ---- | English Elective | 3 |
| ENGH 101 | Composition | 3 |
| ENGH L372 | Introduction to Film | 3 |
| HIST 101T | Foundations of Western Civilization | 3 |
| HIST 125 | Introduction to World History | 3 |
| IT ---- | IT Elective (×5) | 16 |
| IT 104 | Introduction to Computing | 3 |
| MATH 105 | Precalculus Mathematics | 5 |
| MATH 108 | Intro Calculus: Business Applications | 3 |
| UNIV 100 | Freshman Transition | 1 |

</details>

---

## GMU Coursework

### Completed

| Term | Course | Title | Grade |
|---|---|---|---|
| Fall 2024 | IT 102 | Discrete Structures | A- |
| Fall 2024 | IT 214 | Database Fundamentals | B+ |
| Fall 2024 | IT 293 | Applied IT: Junior Transition | B |
| Fall 2024 | IT 304 | IT in the Global Economy | B+ |
| Spring 2025 | IT 105 | IT Architecture Fundamentals | B+ |
| Spring 2025 | IT 213 | Multimedia and Web Design | A |
| Spring 2025 | MBUS 300 | Accounting in a Global Economy | B- |
| Summer 2025 | ENGH 202 | Rhetoric of Simulation Games | A+ |
| Summer 2025 | IT 300 | Modern Telecommunications | B+ |
| Fall 2025 | IT 206 | Object-Oriented Techniques for IT Problem Solving | B+ |
| Fall 2025 | IT 223 | Information Security Fundamentals | B+ |
| Fall 2025 | IT 341 | Data Communications and Networking Principles | B |
| Fall 2025 | STAT 250 | Introductory Statistics I | B+ |
| Spring 2026 | IT 207 | Applied IT Programming | B+ |
| Spring 2026 | IT 216 | Systems Analysis and Design | B+ |
| Spring 2026 | IT 343 | IT Project Management | B+ |
| Spring 2026 | IT 442 | Cloud Infrastructure | B |
| Summer 2026 | ENGH 302 | Advanced Composition (Multidisciplinary) | A |
| Summer 2026 | FAVS 300 | Global Horror Film | A |

### In Progress

| Term | Course | Title |
|---|---|---|
| Fall 2026 | IT 342 | Operating Systems Fundamentals |
| Fall 2026 | IT 451 | Cloud Services Management |
| Fall 2026 | IT 492 | Senior Design Project I |
| Spring 2027 | IT 352 | Security Administration of Linux Systems |
| Spring 2027 | IT 485 | Cloud Operations |
| Spring 2027 | IT 493 | Senior Design Project II |

---

## Experience

### DevSecOps Intern — SupplyBistro
Philadelphia, PA | Aug 2026 – Present | Tech stack: AWS, GitHub, GitHub Actions, ClickUp, Django, Docker

DevSecOps intern on a Django application deployed across four environments: DEV, QA, STAGING, and PROD. I work sprint stories and technical spikes covering release promotion, configuration management, database migrations, CI/CD safety, and monitoring. As of October 2026, my role is shifting toward AWS infrastructure and monitoring.

#### Release Promotion & Deployment Verification
- Promote code across DEV → QA → STAGING → PROD and track pull requests through the pipeline, letting changes flow through each environment rather than cherry-picking into environment branches, which would put them out of sync
- Own the QA promotion gate checklist
- Defining post-deployment verification (smoke checks) for STAGING and Production deployments
- Specifying how verified deployment outcomes automatically update work-item and release state in ClickUp, starting with DEV/QA deployments and then STAGING/PROD

#### Django Configuration Management
- Refactored a monolithic Django settings module into a shared base and explicit per-environment modules (DEV, QA, STAGING, PROD), verified with zero unintended configuration changes using automated before/after fingerprint comparison
- Wrote Python tooling to capture and compare redacted environment configurations, used as audit evidence in pull requests
- Developing startup checks that enforce required Django runtime configuration when the application starts (builds on the settings refactor)

#### Database Migrations & Data Parity
- Built a CI migration gate in GitHub Actions that blocks pull requests with missing, conflicting, or broken Django migrations
- Leading a spike on synchronizing the existing DEV, QA, STAGING, and PROD databases to an approved Django migration baseline
- Developing a controlled migration-authoring workflow for developers, prototyped in an isolated sandbox repository before rollout to the main application
- Leading a spike defining a production-representative data refresh for STAGING

#### CI/CD Safety
- Building an isolated, unprivileged sandbox GitHub Actions workflow for testing pipeline changes away from the production codebase
- Ran the test cases validating reliable linting in CI

#### Monitoring & Observability
- Leading a non-production proof-of-concept spike evaluating AWS CloudWatch as the company's primary monitoring and observability platform
- Monitor and troubleshoot Docker environments

---

## Projects

### AI Security Monitor
Event-driven cloud security monitoring solution that automatically analyzes AWS account activity using AWS CloudTrail logs.

- Configured CloudTrail to deliver audit logs to Amazon S3 and trigger AWS Lambda functions through S3 event notifications
- Developed a Python-based Lambda function to parse CloudTrail records, identify security-relevant events, and perform automated risk analysis using Amazon Bedrock foundation models
- Stored security findings and AI-generated assessments in Amazon DynamoDB for historical tracking and investigation
- Integrated Amazon SNS email notifications to automatically alert administrators when high-risk or critical security events were detected

*Technologies:* AWS CloudTrail, Amazon S3, AWS Lambda, Python, Amazon Bedrock, Amazon DynamoDB, Amazon SNS

### Sonically — Mood-Based Song Recommender
[GitHub](https://github.com/tre-mac/Sonically) | PatriotHacks; Bitlab (2026) | In progress

Web app where users type their mood or situation into a search bar and get song recommendations that match it.

- Building with a six-person team split into a frontend/design team and an AWS/backend team; I work on the backend
- Responsible for the Amazon Bedrock and Amazon DynamoDB parts of the backend
- Serverless architecture: static frontend on Amazon S3 and CloudFront, backend API on Amazon API Gateway (HTTP API) and AWS Lambda, with a DynamoDB cache and the Spotify API
- Building a chatbot endpoint (`POST /chat`) on Lambda that uses Claude Haiku 4.5 through Amazon Bedrock
- CI/CD through AWS CodePipeline from GitHub (Source → Deploy), with `main` kept deployable and one feature branch per person or task
- Designed to keep running costs as low as possible

*Technologies:* HTML, CSS, JavaScript, Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon Bedrock, Amazon DynamoDB, Spotify API, AWS CodePipeline, GitHub

### Job Application Tracker
[LinkedIn post](https://lnkd.in/p/eZPTfC6H) | Version 3 (Nov 2026)

A job tracking system built from a team of GrokBots, plus a system that keeps me growing and evolving with my target roles.

- **Job Search Team:** three bots each search one job board: Lin (LinkedIn), Inny (Indeed), and HS (Handshake)
- **Google Sheet Team:** Finder organizes the jobs into tables by job role, and Checker makes sure every job in the tables is less than 5 days old
- **Growth Team:** LabBuilder works with the Job Search Team and Claude to generate labs based on the skills the bots flag as valuable. Because I already use Claude to build labs, it knows the structure and layout I'm looking for
- A few clients are trying the app, and I consult with them to set it up

*Tools:* GrokBots, Claude, Google Sheets

### Senior Capstone — Salon Business Sponsor (IT 492 / IT 493)
GMU Senior Design Project | Six-person team | Fall 2026 – Spring 2027 | My role: Agenda and Communication Manager

Team capstone delivering IT solutions for a real business sponsor. Our first sponsor project, an exam proctoring system for a GMU office, closed when the office decided to build its own version. The team then took on a salon business and selected three solutions: a Digital Receptionist System, a modern website, and customer kiosks.

- Owned the team's project communication management across all Assignment 4 deliverables: the Project Communication Plan and Communication Reports 4.1, 4.2, and 4.3
- Built the Project Communication Plan, including the sponsor meeting schedule, agendas, a RACI chart covering all 14 course assignments, and a plan tracking the sponsor's data requirements
- Sent meeting agendas to sponsors at least two days ahead of each meeting and delivered detailed minutes afterward
- Documented each sponsor meeting in communication reports covering discussion and outcomes, problems, plan changes, and project plan updates
- Documented the first sponsor's review of six candidate IT solutions and the decision to close that project
- Coordinated communication for an in-person visit with the salon sponsor, where the website redesign and kiosk were approved and an AI cosmetic solution was ruled out as out of scope
- Recorded the kiosk hardware decision from that visit: Apple iPad, chosen for low cost, familiarity, easy installation, brand fit, and portability
- Presented the project, team, and sponsor communication plans and the solution selection in the final IT 492 presentation

*Tools & platforms:* Squarespace, Apple iPad (Guided Access), Microsoft Word

---

## Workshops

- Hackathon '24
  - Built a website used for tracking crime and suspicious behavior on a school campus
- GMU x AWS AI& AI Security Workshop (2026)
- Azure Workshop
  - Learned how to deploy websites to Azure Static Web Apps
- PatriotHacks; Bitlab (2026)
  - Building a mood-based song recommender: the app finds songs for the user based on the mood they're in

---

## Certifications

- Microsoft Certified: Azure Fundamentals (AZ-900)
- AWS Certified Cloud Practitioner
- AWS Certified AI Practitioner

---

## Skills

- **Programming:** Python, Java, SQL, Bash, YAML
- **CI/CD & DevOps:** GitHub Actions, GitHub CLI, pre-commit hooks, Docker
- **Security:** Secrets handling and redaction, secret scanning, SAST (Bandit)
- **Tools & Operating Systems:** Linux, macOS

### Skills from Certifications

<details>
<summary><b>AWS Certified Cloud Practitioner</b></summary>

- **Cloud concepts:** Benefits of the AWS Cloud, AWS Well-Architected Framework design principles, cloud migration strategies, cloud economics
- **Security & compliance:** AWS shared responsibility model; cloud security, governance, and compliance concepts; AWS access management (IAM users, groups, roles, policies, MFA, root account protection); AWS security services and resources
- **Cloud technology & services:** Ways to deploy and operate in AWS (Management Console, CLI, SDKs, infrastructure as code); AWS global infrastructure (Regions, Availability Zones, edge locations); compute (Amazon EC2, AWS Lambda, containers); databases (Amazon RDS, Amazon DynamoDB); networking (Amazon VPC, Amazon CloudFront, Amazon Route 53); storage (Amazon S3, Amazon EBS, Amazon EFS); AI/ML and analytics services; monitoring (Amazon CloudWatch, AWS CloudTrail)
- **Billing, pricing & support:** AWS pricing models (On-Demand, Reserved Instances, Savings Plans, Spot); billing, budget, and cost management tools (AWS Budgets, AWS Cost Explorer, AWS Pricing Calculator, AWS Organizations); AWS Support plans and technical resources

</details>

<details>
<summary><b>AWS Certified AI Practitioner</b></summary>

- **AI & ML fundamentals:** AI, ML, and deep learning concepts; inferencing; supervised, unsupervised, and reinforcement learning; choosing ML techniques (regression, classification, clustering); the ML development lifecycle and MLOps; model and business metrics
- **Generative AI fundamentals:** Tokens, embeddings, transformers, foundation models, and diffusion models; capabilities and limitations of generative AI for business problems; AWS services for building generative AI applications
- **Applications of foundation models:** Model selection and inference parameters; Retrieval Augmented Generation (RAG) and vector stores; agents; prompt engineering (zero-shot, few-shot, chain-of-thought, prompt templates); fine-tuning and other customization methods; evaluating foundation model performance (e.g. ROUGE, BLEU, BERTScore)
- **Responsible AI:** Bias, fairness, safety, and veracity; transparent and explainable models
- **Security, compliance & governance for AI:** Securing AI systems (IAM, encryption, data security, prompt injection); governance and compliance for AI systems
- **AWS AI services:** Amazon Bedrock (Agents, Guardrails, Knowledge Bases), Amazon SageMaker, Amazon Q, Amazon Comprehend, Amazon Rekognition, Amazon Lex, Amazon Polly, Amazon Transcribe, Amazon Translate, Amazon Textract, Amazon Kendra

</details>

<details>
<summary><b>Microsoft Certified: Azure Fundamentals (AZ-900)</b></summary>

- **Cloud concepts:** Shared responsibility model; public, private, and hybrid cloud models; consumption-based and cloud pricing models; serverless; high availability, scalability, reliability, predictability, security, governance, and manageability; IaaS, PaaS, and SaaS
- **Azure architecture:** Regions, region pairs, sovereign regions, availability zones, and datacenters; resources, resource groups, subscriptions, and management groups
- **Compute & networking:** Containers, virtual machines, and functions; Virtual Machine Scale Sets, availability sets, and Azure Virtual Desktop; application hosting options; virtual networks, subnets, peering, Azure DNS, VPN Gateway, and ExpressRoute; public and private endpoints
- **Storage:** Azure Storage services, storage tiers, redundancy options, and storage account types; file movement (AzCopy, Azure Storage Explorer, Azure File Sync); migration (Azure Migrate, Azure Data Box)
- **Identity, access & security:** Microsoft Entra ID and Entra Domain Services; SSO, MFA, and passwordless authentication; external identities; Conditional Access; role-based access control (RBAC); Zero Trust; defense in depth; Microsoft Defender for Cloud
- **Cost management:** Factors that affect cost, the pricing calculator, cost management tools, and resource tags
- **Governance & compliance:** Microsoft Purview, Azure Policy, and resource locks
- **Management & deployment:** Azure portal, Cloud Shell, Azure CLI, Azure PowerShell, Azure Arc, infrastructure as code, Azure Resource Manager (ARM) and ARM templates
- **Monitoring:** Azure Advisor, Azure Service Health, Azure Monitor (Log Analytics, alerts, Application Insights)

</details>
