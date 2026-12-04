# ![Laura de Freitas — Backend Software Engineer · Java & Spring Boot](assets/profile-banner.svg)

[Português (Brasil)](README.pt-BR.md)

I’m a **Backend Software Engineer at Bradesco**, based in Recife, Brazil. I build and modernize **Java and Spring Boot** services for Open Finance and investments, with a focus on business rules and integration across systems. **2x Microsoft Azure Certified**.

## Engineering at Bradesco

*January 2024 to present*

- **Open Finance · Payments with redirection.** Contributed to backend services for interbank payments and transfers in investment flows. Worked on consent handling, transaction states, integration contract validation, and error handling across systems.
- **Open Finance · Recurring payments.** I contribute to automating transfers for investments through recurring payment consents. I evolve API contracts, handle transaction rejections, and work with other teams and architects to refactor use cases with the Strategy pattern while preserving compatibility with the existing flow.
- **Fixed-income investments.** Develop and maintain REST APIs for investment purchases, redemptions, and cancellations. Integrate with legacy systems, validate business rules, and investigate transaction failures and inconsistencies.
- **Azure and legacy modernization.** Contributed to migrating and adapting services to Azure while preserving business rules and legacy integrations. Use application monitoring to investigate issues across systems.

## Featured personal project

### [Policy Billing Engine](https://github.com/lauradefreitas2/policy-billing-engine)

A recurring billing engine for mobile device insurance, built with **Java 21 and Spring Boot**. It models policy issuance, monthly billing, suspension and cancellation for nonpayment, and reinstatement of suspended policies once overdue balances are settled.

- **Billing consistency.** Unique billing cycles, idempotent payment confirmations, and database row locks prevent duplicate cycles and settlements. Payment receipts and policy state changes are recorded in one transaction.
- **Failure recovery.** Clustered Quartz jobs recover missed billing cycles. A transactional outbox publishes policy cancellation events to RabbitMQ with publisher confirms and retries. Delivery is at least once, so consumers must be able to handle duplicates.
- **Security and verification.** Uses OAuth 2.0 with JWTs issued by Keycloak and HMAC-signed payment webhooks. Integration tests exercise concurrent payments and outbox recovery. ArchUnit checks that domain code stays independent of infrastructure.

## Technical skills

- **Backend and integration · Professional.** Java, Spring Boot, REST APIs, API contract evolution, and integration with distributed and legacy systems.
- **Cloud and operations · Professional.** Microsoft Azure, application monitoring with Dynatrace, and load testing with JMeter.
- **Architecture and processing · Personal projects.** Hexagonal architecture, domain modeling, concurrent and asynchronous processing, RabbitMQ, and Quartz.
- **Persistence and security · Personal projects.** Spring Data JPA, Hibernate, PostgreSQL, Flyway, Spring Security, OAuth 2.0, and Keycloak.
- **Testing and tooling · Personal projects.** Maven, JUnit, Mockito, Testcontainers, ArchUnit, JaCoCo, Docker Compose, GitHub Actions, and metrics with Micrometer and Prometheus.

## Microsoft certifications

- Microsoft Certified: Azure Fundamentals (AZ-900)
- Microsoft Certified: Azure Data Fundamentals (DP-900)

## Contact

[Laura de Freitas on LinkedIn](https://www.linkedin.com/in/lauradefreitas/)
