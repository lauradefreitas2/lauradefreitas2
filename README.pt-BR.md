# ![Laura de Freitas — Engenheira de Software Backend · Java e Spring Boot](assets/profile-banner.svg)

[English](README.md)

Sou **Engenheira de Software Backend no Bradesco**, em Recife, Pernambuco. Desenvolvo e modernizo serviços em **Java e Spring Boot** para Open Finance e investimentos, com foco em regras de negócio e integração entre sistemas. **Tenho duas certificações Microsoft Azure**.

## Engenharia no Bradesco

*Desde janeiro de 2024*

- **Open Finance · Pagamentos com redirecionamento.** Contribuí para serviços de pagamentos e movimentações entre instituições em jornadas de investimento. Trabalhei com consentimentos, estados transacionais, validação de contratos de integração e tratamento de falhas entre sistemas.
- **Open Finance · Pagamentos recorrentes.** Contribuo para automatizar transferências para investimentos por meio de consentimentos recorrentes. Evoluo contratos de APIs e trato rejeições transacionais. Em colaboração com outras equipes e profissionais de arquitetura, refatoro casos de uso com o padrão Strategy para separar os fluxos e manter a compatibilidade.
- **Investimentos em renda fixa.** Desenvolvo e mantenho APIs REST para aplicações, resgates e cancelamentos. Integro sistemas legados, valido regras de negócio e investigo falhas e inconsistências nas transações.
- **Azure e modernização de sistemas legados.** Contribuí para migrar e adaptar serviços ao Azure, preservando as regras de negócio e as integrações existentes. Uso o monitoramento de aplicações para investigar falhas entre sistemas.

## Projeto pessoal em destaque

### [Policy Billing Engine](https://github.com/lauradefreitas2/policy-billing-engine)

Motor de faturamento recorrente para seguros de dispositivos móveis, desenvolvido em **Java 21 e Spring Boot**. Abrange emissão de apólices, cobrança mensal, suspensão e cancelamento por inadimplência, além da reativação de apólices suspensas após a quitação de débitos vencidos.

- **Consistência do faturamento.** Ciclos de cobrança únicos, confirmações idempotentes de pagamento e bloqueios de linha no banco evitam ciclos e liquidações em duplicidade. Recibos e mudanças de estado da apólice são registrados na mesma transação.
- **Recuperação após falhas.** Jobs do Quartz em cluster recuperam ciclos que deixaram de ser gerados. Um outbox transacional publica eventos de cancelamento no RabbitMQ com confirmação de publicação e novas tentativas. A entrega é *at-least-once*, por isso os consumidores precisam lidar com duplicatas.
- **Segurança e testes.** Usa OAuth 2.0 com JWTs emitidos pelo Keycloak e webhooks de pagamento assinados com HMAC. Testes de integração verificam pagamentos concorrentes e a recuperação do outbox. O ArchUnit verifica a independência do domínio em relação à infraestrutura.

## Competências técnicas

- **Backend e integração · Atuação profissional.** Java, Spring Boot, APIs REST, evolução de contratos de APIs e integração com sistemas distribuídos e legados.
- **Nuvem e operação · Atuação profissional.** Microsoft Azure, monitoramento de aplicações com Dynatrace e testes de carga com JMeter.
- **Arquitetura e processamento · Projetos pessoais.** Arquitetura hexagonal, modelagem de domínio, processamento concorrente e assíncrono, RabbitMQ e Quartz.
- **Persistência e segurança · Projetos pessoais.** Spring Data JPA, Hibernate, PostgreSQL, Flyway, Spring Security, OAuth 2.0 e Keycloak.
- **Testes e ferramentas · Projetos pessoais.** Maven, JUnit, Mockito, Testcontainers, ArchUnit, JaCoCo, Docker Compose, GitHub Actions e métricas com Micrometer e Prometheus.

## Certificações Microsoft

- Microsoft Certified: Azure Fundamentals (AZ-900)
- Microsoft Certified: Azure Data Fundamentals (DP-900)

## Contato

[Laura de Freitas no LinkedIn](https://www.linkedin.com/in/lauradefreitas/)
