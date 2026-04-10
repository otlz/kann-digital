<p align="center">
  <img src="kd-logo.svg" alt="KANN-Digital Logo" width="80">
</p>

<h1 align="center">KANN-Digital</h1>

<p align="center">
  Die digitale KANN-Liste — eine Lernplattform für den Mathematikunterricht an beruflichen Schulen.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap 5">
  <img src="https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white" alt="HTMX">
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/Version-0.3.13-blue?style=flat-square" alt="Version">
</p>

---

## Über das Projekt

[KANN-Digital](https://kann-digital.de) ist eine Webanwendung für das Berufliche Gymnasium und die Fachoberschule in Hessen. Schülerinnen und Schüler bearbeiten parametrisierte Diagnosetests und erhalten automatisch eine individuelle KANN-Liste — eine Kompetenzübersicht im Ampelsystem (grün / gelb / rot). Lehrkräfte sehen aggregierte Ergebnisse und können KI-gestützt neue Aufgaben generieren.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Schülerbereich

- Parametrisierte Diagnosetests (offene Eingabe & Single-Choice)
- Automatisch generierte KANN-Liste mit Ampelbewertung
- KI-Copilot für Tipps und Lösungswege (GPT-4o)
- Dashboard mit Kreisdiagramm, Verlaufskurven und Balkendiagramm
- Scoreboard mit Sterne-System
- Zugang zu Theorie, Videos und Übungsaufgaben

</td>
<td width="50%" valign="top">

### Lehrerbereich

- Kurs- und Klassenverwaltung
- Aggregierte KANN-Listen aller Schüler im Überblick
- Detailansicht pro Schüler und Kompetenz
- Testergebnisse mit Balkendiagrammen nach Klasse und Kapitel
- KI-gestützte Aufgabengenerierung mit Variationen
- Testgestaltung mit automatischer Auswertung

</td>
</tr>
</table>

## Screenshots

<details>
<summary><strong>Schüleransicht</strong></summary>
<br>

**Dashboard** — Übersicht mit Kreisdiagramm (aktueller Stand), Verlaufskurven (Historie) und Balkendiagramm

![Dashboard Schüler](screenshots/student-dashboard.png)

**Diagnosetest** — Parametrisierte Mathematikaufgaben mit LaTeX-Rendering und Sofortfeedback (grün/gelb/rot)

![Diagnosetest](screenshots/student-test.png)

**KANN-Liste** — Individuelle Kompetenzübersicht im Ampelsystem mit Links zu Theorie, Videos und Übungen

![KANN-Liste Schüler](screenshots/student-kann-liste.png)

**Scoreboard** — Gamification mit Sterne-System und Kurs-Rangliste

![Scoreboard](screenshots/student-scoreboard.png)

</details>

<details>
<summary><strong>Lehreransicht</strong></summary>
<br>

**Dashboard** — Kursübersicht mit aggregierten Statistiken und Kursauswahl

![Dashboard Lehrer](screenshots/teacher-dashboard.png)

**KANN-Listen** — Kompetenzübersicht aller Schüler eines Kurses auf einen Blick (Ampelfarben pro Kompetenzbereich)

![KANN-Listen Lehrer](screenshots/teacher-kann-liste.png)

**Testgestaltung** — Aufgaben mit Funktionsgraphen (JSXGraph) und KI-gestützter Variationsgenerierung

![Testgestaltung](screenshots/teacher-testgen.png)

**Testergebnisse** — Balkendiagramme nach Klasse und Kapitel zur Analyse von Stärken und Schwächen

![Testergebnisse](screenshots/teacher-results.png)

</details>

## Tech-Stack

| Bereich | Technologie |
|---|---|
| Backend | PHP, MariaDB (PDO) |
| Frontend | Bootstrap 5, HTMX |
| Mathematik | MathLive, MathJax, CortexJS, JSXGraph |
| Diagramme | Chart.js |
| KI | OpenAI API (GPT-4o) |
| Hosting | Apache, Shared Hosting |

## Hinweis

> Dies ist ein **Closed-Source-Projekt**. Dieses Repository dient als Projektübersicht — der Quellcode ist nicht öffentlich verfügbar.

## Autor

**Navin Dass** — Studienrat für Mathematik, Informatik und Wirtschaft

- [kann-digital.de](https://kann-digital.de)
- [trivial.xyz](https://trivial.xyz)
- [GitHub: @otlz](https://github.com/otlz)

## Lizenz

Alle Rechte vorbehalten. © 2022–2024 [trivial.xyz](https://trivial.xyz)
