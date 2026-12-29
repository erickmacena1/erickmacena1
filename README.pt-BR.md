<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.svg">
  <img src="assets/banner-pt-light.svg" width="720" alt="Erick Macena, Engenheiro de Software Full Stack">
</picture>

Conecto APIs, sistemas legados, bancos de dados e regras de negócio. São 5 anos com aplicações web, integrações e automação de processos, principalmente em plataformas de governo.

**Aberto a vagas remotas.**

[LinkedIn](https://www.linkedin.com/in/erickmacena1) &nbsp;&nbsp; [erickmacena2@gmail.com](mailto:erickmacena2@gmail.com) &nbsp;&nbsp; [Read in English](README.md)

## Caso: de 30 para menos de 5 minutos

A viabilidade de localização em Contagem (MG) exigia cerca de 30 minutos de análise por solicitação. Projetei e entreguei sozinho a automação ponta a ponta, integrada à JUCEMG.

```mermaid
flowchart TD
    A[Solicitação] --> B[Regras de uso e<br>ocupação do solo]
    B --> C{Resolve<br>automaticamente?}
    C -- Sim --> E[Resultado e PDF<br>enviados à JUCEMG]
    C -- Não --> D[Análise manual]
    D --> E
```

**O que construí:** serviços Python no ArcGIS Enterprise, rotinas agendadas em lote, regras de aprovação, tratamento de exceções, esquemas e índices no MySQL e a integração com a JUCEMG, com testes de regressão e E2E.

**Resultado:** em produção, atende centenas de solicitações por mês em menos de 5 minutos cada, e a análise humana fica nas exceções.

## Stack principal

<p>
  <img src="assets/python.svg" width="44" height="44" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="assets/react.svg" width="44" height="44" alt="React" title="React">&nbsp;&nbsp;
  <img src="assets/typescript.svg" width="44" height="44" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <img src="assets/javascript.svg" width="44" height="44" alt="JavaScript" title="JavaScript">&nbsp;&nbsp;
  <img src="assets/csharp.svg" width="44" height="44" alt="C#/.NET" title="C#/.NET">&nbsp;&nbsp;
</p>

Python, React, TypeScript, JavaScript, C#/.NET

<details>
<summary>Mais ferramentas e práticas</summary>

- **Frameworks e nuvem:** Next.js, Docker, AWS
- **Práticas e IA:** SOLID, Domain-Driven Design, Spec-Driven Development, IA generativa, agentes de IA (Claude Code, Antigravity, OpenCode, Pi)
- **Back-end:** Node.js, Express, FastAPI, REST, SOAP, OAuth 2.0
- **Front-end:** HTML, CSS, Tailwind CSS
- **Dados:** PostgreSQL, MySQL, SQL, Pandas
- **Testes e DevOps:** Cypress, Git, Azure DevOps, CI/CD, SonarQube, Linux, Windows
- **GIS:** ArcGIS Enterprise, ArcPy, ArcGIS API for Python, ArcGIS Maps SDK

</details>

## Também

- **Desempenho:** levei o recorte de mapa para o servidor e reduzi downloads de vários GB para algumas centenas de MB.
- **Mentoria:** monitor de frontend em três edições de um programa de estágio, com 4 a 6 estagiários em cada.
- **Idiomas:** português (nativo), inglês (C1, certificação EF SET).
