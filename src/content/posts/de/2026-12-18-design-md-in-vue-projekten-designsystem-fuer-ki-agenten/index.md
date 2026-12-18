---
title: "DESIGN.md in Vue-Projekten: Das Designsystem, das auch KI-Agenten verstehen"
description: "Google Labs hat DESIGN.md als offenes Format veröffentlicht: Design-Tokens als YAML plus Regeln in Markdown. So nutzen Vue-Teams die Datei, damit Copilot, Claude Code und Cursor Komponenten im eigenen Look bauen, inklusive Tailwind-Export und Kontrast-Check."
author: "Robin Böhm"
published_at: 2026-12-18T10:00:00.000Z
categories: "vuejs frontend ki"
header_image: header.jpg
---

**TL;DR:** DESIGN.md ist ein offenes Format von Google Labs, das ein Designsystem in einer einzigen Markdown-Datei beschreibt: maschinenlesbare Tokens im YAML-Frontmatter, dazu Regeln und Begründungen als Fließtext. Legt man die Datei ins Vue-Projekt, generieren KI-Coding-Agents Komponenten, die zum eigenen Look passen. Die CLI `@google/design.md` prüft Kontraste nach WCAG und exportiert die Tokens direkt als Tailwind-v4-`@theme`.

Wer mit Claude Code, Cursor oder GitHub Copilot Vue-Komponenten generieren lässt, kennt das Problem: Die Komponente funktioniert, sieht aber aus wie jede andere KI-generierte UI. Da ist ein Blau, das nirgends im Styleguide steht, die Abstände sind beliebig, und Buttons haben mal 4 und mal 12 Pixel Radius. Der Agent kennt das Designsystem schlicht nicht. Und selbst wenn er die Farben aus der CSS-Datei liest, weiß er nicht, *wofür* sie gedacht sind.

## Was ist DESIGN.md?

Im April 2026 hat Google Labs die [Entwurfsspezifikation von DESIGN.md als Open Source veröffentlicht](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/). Ursprünglich war das Format das Austauschformat für Design-Regeln in Googles KI-Design-Tool Stitch. Jetzt soll es werkzeugübergreifend funktionieren, damit KI-Agenten verstehen, welche Rolle eine Farbe hat, statt nur ihren Hex-Wert zu kennen. Das [Repository](https://github.com/google-labs-code/design.md) steht unter Apache-2.0-Lizenz. Das Format trägt aktuell die Version `alpha` und wird noch aktiv weiterentwickelt.

Eine DESIGN.md besteht aus zwei Ebenen:

- **Tokens im YAML-Frontmatter:** `colors`, `typography`, `spacing`, `rounded`, `motion` und `components`. Diese Werte sind verbindlich.
- **Markdown-Prosa** in festgelegten Abschnitten: *Overview*, *Colors*, *Typography*, *Layout*, *Elevation & Depth*, *Shapes*, *Motion*, *Voice & Content Strategy*, *Components* und *Do's and Don'ts*. Hier steht, wann und warum ein Token eingesetzt wird.

Genau diese Kombination macht den Unterschied zu einer reinen Token-JSON-Datei. Ein Mensch liest die Begründung, die Maschine die Werte, und ein Sprachmodell kann beides.

## Beispiel: Eine DESIGN.md für ein Vue-Projekt

So könnte eine kompakte DESIGN.md im Root eines Vue-3- oder Nuxt-Projekts aussehen:

```markdown
---
version: alpha
name: Acme Dashboard
colors:
  primary: "#42B883"
  primary-dark: "#16653C"
  surface: "#FFFFFF"
  text: "#1F2937"
  danger: "#DC2626"
typography:
  h1:
    fontFamily: Source Sans 3
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: Source Sans 3
    fontSize: 1rem
rounded:
  sm: 4px
  md: 8px
spacing:
  sm: 8px
  md: 16px
  lg: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary-dark}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
---

## Overview
Ruhiges, datenorientiertes Business-Dashboard. Viel Weißraum, wenige Akzente.

## Colors
`primary` ist ausschließlich für Hervorhebungen und Erfolgszustände da,
nie für Fließtext. Für Text auf Primärflächen immer `primary-dark` als
Hintergrund verwenden, damit der Kontrast stimmt.

## Components
Buttons sind `BaseButton.vue` in `src/components/base/`.
Neue Buttons immer über diese Komponente bauen, nie mit eigenem `<button>`-Styling.

## Do's and Don'ts
- Do: Abstände nur aus der `spacing`-Skala verwenden.
- Don't: Mehr als einen Primary-Button pro Ansicht.
```

Token-Referenzen wie `{colors.primary-dark}` verknüpfen Komponenten mit den Basiswerten. Hover- oder Pressed-Zustände werden als eigene Komponenten-Einträge angelegt, zum Beispiel `button-primary-hover`.

## Die CLI: Linting und Tailwind-Export

Spannend für Vue-Teams wird DESIGN.md durch das npm-Paket [`@google/design.md`](https://github.com/google-labs-code/design.md):

```bash
npm install -D @google/design.md
npx design.md lint DESIGN.md
npx design.md export --format css-tailwind DESIGN.md > src/assets/design-tokens.css
```

`lint` prüft die Struktur, findet kaputte Token-Referenzen und warnt bei Farbkombinationen, die den WCAG-AA-Kontrast von 4.5:1 unterschreiten. Im Beispiel oben würde weiße Schrift auf `#42B883` genau diese Warnung auslösen (Kontrast 2,5:1). Deshalb nutzt der Button `primary-dark`. Der Befehl beendet sich bei Fehlern mit Exit-Code 1 und lässt sich so direkt in die CI einbinden.

`export --format css-tailwind` erzeugt einen `@theme`-Block für **Tailwind CSS v4**, also genau das Format, das moderne Vite-Vue-Projekte mit `@tailwindcss/vite` nutzen. Für Tailwind v3 gibt es `json-tailwind` (für `theme.extend`), für andere Toolchains `dtcg` im W3C-Design-Tokens-Format. Mit `diff` lassen sich zwei Versionen vergleichen, etwa im Pull Request, wenn jemand die Primärfarbe ändert.

Damit wird die DESIGN.md zur einzigen Quelle der Wahrheit: Die Datei, die der KI-Agent liest, ist dieselbe, aus der die Tailwind-Konfiguration entsteht.

## So nutzen KI-Agenten die Datei

Damit Coding-Agents die DESIGN.md auch tatsächlich beachten, reicht ein Verweis in der jeweiligen Projekt-Anleitung, also in `CLAUDE.md`, `AGENTS.md` oder `.github/copilot-instructions.md`:

```markdown
## UI-Entwicklung
Bevor du Vue-Komponenten erstellst oder änderst, lies `DESIGN.md`.
Verwende ausschließlich die dort definierten Tokens (als Tailwind-Klassen)
und bestehende Basis-Komponenten aus `src/components/base/`.
```

Der Prosa-Teil ist dabei kein Beiwerk. Regeln wie „nur ein Primary-Button pro Ansicht" oder „Buttons immer über `BaseButton.vue`" stehen in keiner Token-Datei, verhindern aber genau die Inkonsistenzen, die KI-generierte UIs sonst auszeichnen.

## Was bedeutet das für Vue-Entwickler?

DESIGN.md löst ein Problem, das mit KI-gestützter Entwicklung größer geworden ist: Designsysteme stecken bislang in Figma, in Storybook und in den Köpfen der Teams, aber nicht dort, wo der Agent nachschaut. Eine Markdown-Datei im Repository ist versionierbar, reviewbar und für Mensch wie Maschine lesbar. Für Vue-Projekte mit Tailwind v4 ist der Einstieg besonders einfach, weil der Export direkt das passende `@theme`-Format liefert.

Wichtig ist, die Erwartungen realistisch zu halten: Das Format ist noch `alpha`, und Details können sich ändern. Außerdem ersetzt DESIGN.md keine Komponentenbibliothek. Es beschreibt Regeln, keine fertigen Vue-Komponenten. Am besten funktioniert es zusammen mit gut benannten Basis-Komponenten, auf die die Datei verweist. Wer heute schon regelmäßig UI per Agent generieren lässt, sollte DESIGN.md ausprobieren. Der Aufwand liegt bei einer Stunde, der Gewinn an Konsistenz ist sofort sichtbar.

## Quellen & Weiterführende Links

- 📰 [Google Blog: DESIGN.md wird Open Source](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/)
- 📚 [GitHub: google-labs-code/design.md (Spezifikation & CLI)](https://github.com/google-labs-code/design.md)
- 📚 [Tailwind CSS v4: Theme Variables](https://tailwindcss.com/docs/theme)
- 📚 [W3C Design Tokens Community Group](https://www.designtokens.org/)
- 🎓 **Workshops & Kurse**:
  - [Vue.js & TypeScript Intensiv-Schulung](https://workshops.de/seminare-schulungen-kurse/vuejs-typescript): Komponenten-Architektur und wiederverwendbare Basis-Komponenten in Vue 3
  - [Nuxt.js 3 Intensiv-Schulung](https://workshops.de/seminare-schulungen-kurse/nuxt-js-3-intensiv-workshop): Nuxt-Projekte strukturiert aufsetzen, inklusive Styling und Komponenten-Konventionen
