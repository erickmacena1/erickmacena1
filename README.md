<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.svg">
  <img src="assets/banner-en-light.svg" width="720" alt="Erick Macena, Full Stack Software Engineer">
</picture>

I connect APIs, legacy systems, databases and business rules. 5 years building web applications, integrations and process automation, mostly for government platforms.

**Open to remote roles.**

[LinkedIn](https://www.linkedin.com/in/erickmacena/) &nbsp;&nbsp; [erickmacena2@gmail.com](mailto:erickmacena2@gmail.com) &nbsp;&nbsp; [Leia em português](README.pt-BR.md)

## Case: from 30 to under 5 minutes

Approving a business location in Contagem (Brazil) took about 30 minutes of analysis per request. I designed and delivered the end-to-end automation on my own, integrated with the state Board of Trade (JUCEMG).

```mermaid
flowchart TD
    A[Request] --> B[Land use and zoning rules]
    B --> C{Can it be decided<br>automatically?}
    C -- Yes --> E[Result and PDF<br>sent to JUCEMG]
    C -- No --> D[Manual review]
    D --> E
```

**What I built:** Python services on ArcGIS Enterprise, scheduled batch jobs, approval rules, exception handling, MySQL schemas and indexes, and the JUCEMG integration, covered by regression and end-to-end tests.

**Result:** in production, handling hundreds of requests a month in under 5 minutes each, with people focused on the exceptions.

## Main stack

<p>
  <img src="assets/python.svg" width="44" height="44" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="assets/react.svg" width="44" height="44" alt="React" title="React">&nbsp;&nbsp;
  <img src="assets/typescript.svg" width="44" height="44" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <img src="assets/javascript.svg" width="44" height="44" alt="JavaScript" title="JavaScript">&nbsp;&nbsp;
  <img src="assets/csharp.svg" width="44" height="44" alt="C#/.NET" title="C#/.NET">&nbsp;&nbsp;
</p>

Python, React, TypeScript, JavaScript, C#/.NET

<details>
<summary>More tools and practices</summary>

- **Frameworks and cloud:** Next.js, Docker, AWS
- **Practices and AI:** SOLID, Domain-Driven Design, Spec-Driven Development, generative AI, AI agents (Claude Code, Antigravity, OpenCode, Pi)
- **Back end:** Node.js, Express, FastAPI, REST, SOAP, OAuth 2.0
- **Front end:** HTML, CSS, Tailwind CSS
- **Data:** PostgreSQL, MySQL, SQL, Pandas
- **Testing and DevOps:** Cypress, Git, Azure DevOps, CI/CD, SonarQube, Linux, Windows
- **GIS:** ArcGIS Enterprise, ArcPy, ArcGIS API for Python, ArcGIS Maps SDK

</details>

## Also

- **Performance:** moved map clipping to the server, cutting downloads from several GB to a few hundred MB.
- **Mentoring:** guided frontend interns across three editions of an internship program, 4 to 6 in each.
- **Languages:** Portuguese (native), English (C1, EF SET certified).
