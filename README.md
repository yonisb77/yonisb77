<div align="center">

<a href="https://servicerad.onrender.com"><img src="https://raw.githubusercontent.com/yonisb77/volvo-penta-service/main/frontend/public/apple-touch-icon.png" width="72" alt="Serviceråd" /></a>

# Serviceråd

**Från motordata till verifierad åtgärd.**<br/>
Analytikern skickar ett serviceråd till återförsäljaren, chefen fördelar det och teknikern rapporterar tillbaka vad som hittades.

<a href="https://servicerad.onrender.com"><img src="https://img.shields.io/badge/Öppna_demon-servicerad.onrender.com-0b7285?style=for-the-badge" alt="Öppna demon" /></a>
<a href="https://github.com/yonisb77/volvo-penta-service"><img src="https://img.shields.io/badge/Koden-GitHub-0b1b2b?style=for-the-badge&logo=github" alt="Koden på GitHub" /></a>

<img src="https://img.shields.io/badge/.NET_10-512BD4?logo=dotnet&logoColor=white" alt=".NET 10" />
<img src="https://img.shields.io/badge/React_19-20232a?logo=react&logoColor=61DAFB" alt="React 19" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker" />
<a href="https://github.com/yonisb77/volvo-penta-service/actions/workflows/ci.yml"><img src="https://github.com/yonisb77/volvo-penta-service/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>

<br/><br/>

<a href="https://servicerad.onrender.com"><img src="https://raw.githubusercontent.com/yonisb77/volvo-penta-service/main/docs/skarmdumpar/radslista.png" width="100%" alt="Rådslistan med nyckeltal för svarsgrad och träffsäkerhet" /></a>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/yonisb77/volvo-penta-service/main/docs/skarmdumpar/bedomning.png" alt="Rådet med statussteg, återrapport och bedömning" /></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/yonisb77/volvo-penta-service/main/docs/skarmdumpar/inkorg.png" alt="Chefens inkorg" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Analytikern</b> läser återrapporten och bedömer om rådet var rätt</sub></td>
    <td align="center"><sub><b>Chefen</b> fördelar nya råd till sina tekniker</sub></td>
  </tr>
</table>

</div>

### Så fungerar det

| | Roll | Vad som händer |
| :---: | :--- | :--- |
| 📈 | **Analytiker** | Ser en avvikelse i motordata och skickar ett råd med brådska och svarsdatum till rätt återförsäljare. |
| 🗂️ | **Chef** | Får rådet i inkorgen, försenade först, och tilldelar en tekniker eller avvisar rådet. |
| 🔧 | **Tekniker** | Har motordata och rådet i mobilen och skickar en återrapport med utfall och åtgärd. |
| 🎯 | **Analytiker** | Bedömer om rådet träffade. Svarsgrad och träffsäkerhet följs per typ av råd. |

<img align="right" width="220" src="https://raw.githubusercontent.com/yonisb77/volvo-penta-service/main/docs/skarmdumpar/uppdrag-mobil.png" alt="Teknikerns uppdrag på mobilen" />

### Bakom kulisserna

- **Backend:** ASP.NET Core minimal API på .NET 10, Entity Framework Core, Identity med JWT och roller.
- **Frontend:** React 19, TypeScript och Vite, eget designsystem utan UI-bibliotek.
- **Säkerhet:** varje anrop kontrolleras mot roll och återförsäljare, spärr efter felaktiga inloggningar, CSP och HSTS.
- **Kvalitet:** integrationstester för varje byggd user story och missbruksberättelse, 0 fel mot WCAG 2.1 AA enligt axe-core.
- **Drift:** Docker, PostgreSQL på Neon och Render. GitHub Actions testar, kör ett röktest mot PostgreSQL och driftsätter när `main` är grön.

Testkonton för alla tre roller finns på inloggningssidan.

<br clear="right"/>

<sub>Fiktivt utbildningsprojekt. Alla personer, motorer och data är påhittade, och projektet är inte kopplat till Volvo Penta.</sub>
