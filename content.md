# Anamol Khadka
Senior Software Engineer — Java Microservices · Data Platforms · Generative AI
St. Louis, MO · anamolkhadka87@gmail.com · linkedin.com/in/anamol-khadka

## Intro
Java and data platform engineer with 7+ years modernizing Java systems in
financial services and healthcare, including 2+ years leading technical design.
I've led legacy Java migrations to Spring Boot microservices on Kubernetes,
designed Kafka event-driven pipelines, and shipped a production LangGraph RAG
agent. I bring HIPAA and PCI DSS compliance, performance engineering, and
hands-on leadership of AI-assisted development.

## Selected work

### Production incident triage agent — Edward Jones
An agentic workflow built in LangGraph, with RAG over Snowflake Cortex, that
auto-triages incidents. Supporting LLM classification pipelines built with
LangChain and AWS Bedrock.
- Routes ~85% of tickets to the correct team
- Cut mean triage time ~40%
Stack: LangGraph · LangChain · Snowflake Cortex · AWS Bedrock · Python

### Java 8 monolith to Java 17 microservices — Edward Jones
Led migration of 12 legacy Java 8 monolith modules to Java 17 Spring Boot
microservices on Docker and Kubernetes. Provisioned AWS EKS with Terraform and
deployed through Jenkins pipelines with SonarQube quality gates.
- Releases moved from monthly to weekly
- Production incidents reduced ~30%
Stack: Java 17 · Spring Boot · Docker · Kubernetes · AWS EKS · Terraform · Jenkins

### Batch to near-real-time with Kafka — Edward Jones
Designed an event-driven architecture with Apache Kafka and Kafka Streams that
aggregates account activity events and publishes updates to downstream services.
- Replaced batch-based data syncs with near-real-time updates for
  advisor-facing views
Stack: Apache Kafka · Kafka Streams · Spring Boot

### Governed analytics on Snowflake — Edward Jones
Delivered Python, SQL, and dbt pipelines on Snowflake, orchestrated by Apache
Airflow.
- 25+ governed dimensional models and Sigma dashboards
- Replaced 15 manual reports
- Cut Snowflake compute cost ~25% with incremental models
Stack: Snowflake · dbt · Airflow · Python · SQL · Sigma

## Experience

### Edward Jones — Senior Software Engineer, Java & Data Platforms
St. Louis, MO · February 2024 – Present
- Led technical design for account servicing microservices and analytics
  workstreams across a 7-engineer team; mentored 3 junior engineers through
  code reviews and design coaching.
- Built REST APIs with Spring Data JPA and Hibernate, exposed through Apigee,
  and Angular components (TypeScript, RxJS) powering account views used by
  thousands of financial advisors.
- Reduced p95 API latency from ~800 ms to ~300 ms by profiling services with
  JProfiler, Java Flight Recorder, and Dynatrace.
- Led adoption of GitHub Copilot and Claude Code across 20+ engineers, defining
  responsible-AI guidelines and review standards that validate AI output for
  correctness and security.

### Cigna / Evernorth Health Services — Software Engineer, Java & Data
St. Louis, MO · September 2021 – January 2024
- Modernized eligibility and claims applications by migrating 40+ JSP screens
  to Angular and Java 11 Spring Boot services.
- Migrated on-premises Oracle reporting data to Snowflake, retiring 30+ legacy
  reports and cutting report query time ~60%.
- Reduced nightly eligibility processing from ~6 hours to ~2 hours by
  parallelizing file ingestion with Java ExecutorService across 5M+ member records.
- Orchestrated nightly ETL in Apache Airflow, raising on-time load completion to 99%.
- Protected PHI to HIPAA standards through column-level masking, role-based
  access controls, audit logging, and restricted logs, with zero findings in
  internal compliance reviews.
- Raised unit test coverage from ~45% to 80%+ with JUnit, Mockito, Cucumber,
  and pytest.

### Mastercard — Java Developer
O'Fallon, MO · July 2019 – August 2021
- Migrated 8 legacy EJB modules to Java 8 and Spring MVC services for payment
  workflows, reducing defects ~25%.
- Implemented JMS-based messaging between payment services so downstream
  failures no longer blocked payment processing.
- Built multithreaded, thread-safe reconciliation components, cutting batch
  runtime ~50%.
- Automated daily transaction extracts and reconciliation reports, eliminating
  ~10 hours/week of manual spreadsheet checks.
- Enforced PCI DSS controls for payment data, including restricted logging and
  controlled access to sensitive fields.

## Skills
Languages: Java (8, 11, 17), Python, SQL, TypeScript
Backend: Spring Boot, Spring MVC, Spring Data JPA, Spring Security, Hibernate,
REST APIs, Microservices, OAuth 2.0
Generative AI: LangChain, LangGraph, AWS Bedrock, Snowflake Cortex, RAG,
Agentic Workflows, GitHub Copilot, Claude Code
Streaming: Apache Kafka, Kafka Streams, AWS SQS, JMS, Event-Driven Architecture
Data: Snowflake, Snowpark, dbt, Apache Airflow, Dimensional Modeling, Sigma, Tableau
Cloud & DevOps: AWS (EC2, EKS, S3, RDS), Docker, Kubernetes, Terraform, Apigee,
Jenkins, GitHub Actions
Databases: PostgreSQL, Oracle, SQL Server, MySQL, Redis
Observability: JProfiler, Java Flight Recorder, Dynatrace, Splunk, CloudWatch
Testing: JUnit 5, Mockito, Cucumber, pytest, SonarQube, dbt Tests, Great Expectations
Compliance: HIPAA, PCI DSS

## Education
Master's Degree, Information Technology Management — Webster University, St. Louis, MO

## Contact
Email · LinkedIn · Résumé (PDF: Anamol-Khadka-Resume.pdf)
