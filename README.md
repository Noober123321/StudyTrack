<div align="center">
  <img src="assets/banner.svg" width="100%" alt="StudyTrack – Lernziele, Aufgaben und Fortschritt" />
  <br />
  <a href="https://vuejs.org/"><img src="https://img.shields.io/badge/Vue.js_3-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D" alt="Vue.js 3" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://pinia.vuejs.org/"><img src="https://img.shields.io/badge/Pinia-E8B849?style=flat-square" alt="Pinia" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" /></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" /></a>
  <img src="https://img.shields.io/badge/Storage-localStorage-7957B8?style=flat-square" alt="localStorage" />
  <p><b>Eine Webanwendung zur Organisation von Lernzielen, Aufgaben und persönlichen Lernfortschritten.</b></p>
  <p><a href="#projektübersicht">Übersicht</a> · <a href="#funktionen">Funktionen</a> · <a href="#screenshots">Screenshots</a> · <a href="#systemarchitektur">Architektur</a> · <a href="#installation-und-start">Installation</a></p>
</div>

---

## Projektübersicht

**StudyTrack** vereint Lernzielverwaltung, Aufgabenlisten, Lernzeiterfassung und Fortschrittsübersichten in einer zentralen Webanwendung. Lernende können größere Ziele in einzelne Aufgaben unterteilen, ihre Lernzeiten dokumentieren und den persönlichen Fortschritt anhand von Kennzahlen verfolgen.

Die Anwendung entstand 2026 als eigenständiges Schulprojekt im Rahmen der Ausbildung zum Fachinformatiker für Anwendungsentwicklung. Der veröffentlichte Stand ist eine clientseitige Single-Page-Application mit lokalen Daten und einer beispielhaften sozialen Rangliste. Für die Nutzung ist weder ein Backend noch eine externe Datenbank erforderlich.

<p align="center">
  <a href="assets/screenshots/dashboard.webp"><img src="assets/screenshots/dashboard.webp" width="100%" alt="StudyTrack-Dashboard mit Motivationszitat, vier Kennzahlen und aktuellen Lernzielen" /></a>
  <br />
  <sub>Dashboard – Lernziele, Aufgabenstatus, Lernzeit und durchschnittlicher Fortschritt.</sub>
</p>

## Funktionen

| Funktion | Beschreibung |
| --- | --- |
| **Dashboard** | Zeigt die Anzahl vorhandener Lernziele, erledigte Aufgaben, die gesamte Lernzeit und den durchschnittlichen Zielfortschritt. |
| **Lernzielverwaltung** | Lernziele mit Titel, Beschreibung, Kategorie und Zieldatum anlegen oder löschen. |
| **Aufgabenverwaltung** | Aufgaben zu Lernzielen hinzufügen, abhaken, wieder öffnen und entfernen. |
| **Fortschrittsberechnung** | Automatische Aktualisierung des Zielfortschritts anhand erledigter Aufgaben. |
| **Lernzeiterfassung** | Lernsitzungen mit Datum und Dauer in Minuten erfassen und optional einem Lernziel zuordnen. |
| **Lernstatistik** | Gesamte Lernzeit, Lernzeit der letzten sieben Tage, durchschnittliche Sitzungsdauer und die letzten zehn Sitzungen anzeigen. |
| **Rangliste (Demo)** | Eigene Kennzahlen mit fiktiven Profilen vergleichen und nach Lernzeit, abgeschlossenen Zielen oder Streak sortieren. |
| **Motivation** | Zufällige Motivationszitate aus lokalen Beispieldaten beim Öffnen des Dashboards. |
| **Lokale Speicherung** | Lernziele, Aufgaben und Lernsitzungen bleiben über das Neuladen der Seite hinaus im Browser erhalten. |

## Screenshots

<table>
  <tr>
    <td width="50%" align="center"><a href="assets/screenshots/lernziele.webp"><img src="assets/screenshots/lernziele.webp" width="100%" alt="Lernzielverwaltung mit Kategorien, Fortschrittsbalken und Aufgabenlisten" /></a><br /><b>Lernziele &amp; Aufgaben</b><br /><sub>Ziele organisieren und Aufgaben abhaken</sub></td>
    <td width="50%" align="center"><a href="assets/screenshots/lernzeiten.webp"><img src="assets/screenshots/lernzeiten.webp" width="100%" alt="Lernzeiten mit Kennzahlen, Sieben-Tage-Diagramm und Lernsitzungen" /></a><br /><b>Lernzeiten</b><br /><sub>Zeiten erfassen und Lernaktivität verfolgen</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><a href="assets/screenshots/rangliste.webp"><img src="assets/screenshots/rangliste.webp" width="85%" alt="Soziale Rangliste mit eigenen Kennzahlen und vier fiktiven Profilen" /></a><br /><b>Freunde &amp; Rangliste</b><br /><sub>Sortierbarer Vergleich mit fiktiven Profilen</sub></td>
  </tr>
</table>

<sub>Alle Screenshots zeigen die laufende Anwendung mit den enthaltenen Beispieldaten. Die Bilder lassen sich für eine größere Ansicht anklicken.</sub>

## Systemarchitektur

<p align="center"><img src="assets/architecture.svg" width="100%" alt="Clientseitige Architektur: Vue-Ansichten, Pinia-Store, localStorage und Mock-Daten" /></p>

| Komponente | Aufgabe |
| --- | --- |
| **Vue 3 / TypeScript** | Benutzeroberfläche, Formulare, reaktive Kennzahlen und Interaktionslogik. |
| **Vue Router** | Navigation zwischen Dashboard, Lernzielen, Lernzeiten und sozialer Rangliste. |
| **Pinia** | Zentraler reaktiver Zustand für Lernziele, Lernsitzungen und Beispieldaten der Rangliste. |
| **localStorage** | Persistente JSON-Speicherung der Lernziele (einschließlich Aufgaben) und Lernsitzungen im Browser. |
| **mockData.ts** | Initiale Lernziele, Lernsitzungen, fiktive Freundesprofile und Motivationszitate. |

Beim Initialisieren lädt der Store vorhandene Daten aus `localStorage` oder verwendet die mitgelieferten Beispieldaten. Tiefe Vue-Watcher speichern Änderungen an Lernzielen und Sitzungen automatisch. Die Ansichten greifen auf denselben reaktiven Store zu; berechnete Kennzahlen werden aus dessen Daten abgeleitet. Die Freundesprofile stammen ausschließlich aus den Mock-Daten, die Zitate werden direkt vom Dashboard geladen.

### Routen

| Route | Ansicht |
| --- | --- |
| `/` | Dashboard |
| `/goals` | Lernziele und Aufgaben |
| `/studytime` | Lernzeiterfassung und Statistik |
| `/social` | Freunde und Rangliste (Demo) |

## Datenmodell

<p align="center"><img src="assets/data-model.svg" width="100%" alt="TypeScript-Interfaces Goal, Task, StudySession, Friend und MotivationalQuote mit ihren Zuordnungen" /></p>

Die Datenstrukturen sind als TypeScript-Interfaces in `src/types/index.ts` definiert. Ein Lernziel (`Goal`) enthält eine Liste von Aufgaben (`Task`). Eine Lernsitzung (`StudySession`) kann über `goalId` einem Ziel zugeordnet werden. Die Dauer einer Sitzung wird in Minuten gespeichert. `Friend` und `MotivationalQuote` modellieren die lokalen Beispieldaten.

### Fortschritt und Kennzahlen

Der Zielfortschritt wird aus dem Verhältnis erledigter Aufgaben zu allen Aufgaben berechnet und auf ganze Prozent gerundet. Ein Ziel ohne Aufgaben hat einen Fortschritt von 0 %.

```text
Zielfortschritt = round(erledigte Aufgaben / alle Aufgaben × 100)
```

Beispiel: Zwei erledigte Aufgaben von vier entsprechen 50 %. Das Dashboard bildet den arithmetischen Mittelwert der einzelnen Zielfortschritte, unabhängig von der Anzahl ihrer Aufgaben. Die Lernzeit ergibt sich aus der Summe der erfassten Sitzungsdauern; die durchschnittliche Sitzungsdauer aus der Gesamtdauer geteilt durch die Anzahl der Sitzungen.

## Technologiestack

| Technologie | Einsatzbereich |
| --- | --- |
| Vue.js 3 / Composition API | Komponenten und reaktive Anwendungslogik |
| TypeScript | Typisierung der Daten und Funktionen |
| Pinia | Zustandsverwaltung |
| Vue Router | Clientseitige Navigation |
| Tailwind CSS | Layout, Gestaltung und responsive Komponenten |
| shadcn-vue / Reka UI | Wiederverwendbare UI-Komponenten |
| Lucide Vue | Icons |
| Vite / npm | Entwicklungsserver, Build und Abhängigkeiten |
| Web Storage API | Lokale Datenpersistenz |

## Projektstruktur

```text
StudyTrack/
├── src/
│   ├── components/ui/        # Wiederverwendbare UI-Komponenten
│   ├── data/
│   │   └── mockData.ts       # Initial- und Beispieldaten
│   ├── lib/
│   │   └── utils.ts          # Hilfsfunktionen für UI-Klassen
│   ├── router/
│   │   └── index.ts          # Routing
│   ├── stores/
│   │   └── studyStore.ts     # Pinia-Store und lokale Persistenz
│   ├── types/
│   │   └── index.ts          # TypeScript-Interfaces
│   ├── views/
│   │   ├── DashboardView.vue
│   │   ├── GoalsView.vue
│   │   ├── StudyTime.vue
│   │   └── SocialView.vue
│   ├── App.vue              # Layout und Navigation
│   ├── main.ts              # Initialisierung der Anwendung
│   └── style.css            # Globale Styles
├── index.html
├── package.json
├── package-lock.json
├── tailwind.config.js
└── vite.config.ts
```

## Installation und Start

### Voraussetzungen

- Node.js 22 ab Version 22.12 (oder eine neuere unterstützte Version; Vite 7 unterstützt auch Node.js 20 ab 20.19).
- npm und Git.
- Ein moderner Webbrowser mit aktiviertem `localStorage`.

Eine MySQL-Instanz, ein NestJS-Server und API-Zugangsdaten sind für diesen Projektstand nicht notwendig.

### Lokal ausführen

```bash
git clone https://github.com/Noober123321/StudyTrack.git
cd StudyTrack
npm ci
npm run dev
```

Anschließend die im Terminal ausgegebene Adresse öffnen (standardmäßig `http://localhost:5173`). Beim ersten Start stehen bereits Beispieldaten zur Verfügung.

### Build und Vorschau

```bash
npm run build
npm run preview
```

Der Build führt zunächst die TypeScript-Prüfung mit `vue-tsc` durch und erstellt anschließend das Produktionsbundle mit Vite im Verzeichnis `dist/`. Bei einem Deployment auf einen statischen Webserver muss für die Vue-Router-History-Routen ein SPA-Fallback auf `index.html` eingerichtet werden.

### Beispieldaten zurücksetzen

Um nur die lokal gespeicherten StudyTrack-Ziele und Lernzeiten zurückzusetzen, können in der Entwicklerkonsole des Browsers folgende Befehle auf der StudyTrack-Seite ausgeführt werden:

```js
localStorage.removeItem('study_goals');
localStorage.removeItem('study_sessions');
location.reload();
```

**Achtung:** Dadurch gehen eigene lokal erfasste Ziele, Aufgaben und Sitzungen verloren. Die Anwendung lädt wieder die mitgelieferten Beispieldaten.

## Projektstand und Ausblick

Die aktuelle Version konzentriert sich auf die lokal nutzbare Lernorganisation. Die soziale Ansicht demonstriert den Vergleich anhand fiktiver Profile; ein vernetztes Mehrbenutzersystem ist nicht implementiert. Die Schaltfläche zum Hinzufügen von Freunden ist ein UI-Platzhalter, der eigene Streak ist ein fester Beispielwert. Die als „Durchschnitt/Tag“ beschriftete Kennzahl in der Lernzeiten-Ansicht entspricht im aktuellen Code dem Durchschnitt pro Sitzung.

Die ursprünglich geplante Backend-Anbindung mit NestJS und MySQL sowie Registrierung, Login und geräteübergreifende Synchronisierung sind mögliche Erweiterungen, nicht Bestandteil des veröffentlichten Stands. Die vorliegende Version benötigt keine Serverkomponente.

---

<p align="center"><sub>StudyTrack · Vue.js &amp; TypeScript · Schulprojekt 2026</sub></p>
