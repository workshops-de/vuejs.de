---
title: "API-Keys in Nuxt sicher verwalten: Lehren aus dem Railway-Leak"
description: "Beim Railway-Leak im Oktober 2026 haben Angreifer Umgebungsvariablen und API-Keys entschlüsselt. Was Vue- und Nuxt-Teams daraus lernen: runtimeConfig richtig nutzen, Keys nie ins Client-Bundle bringen und Rotation einplanen."
author: "Robin Böhm"
published_at: 2026-12-18T12:00:00.000Z
categories: "nuxt vuejs security"
header_image: header.jpg
---

**TL;DR:** Beim Sicherheitsvorfall bei Railway im Oktober 2026 haben Angreifer verschlüsselte Umgebungsvariablen abgegriffen und zum Teil entschlüsselt, vor allem API-Keys von KI-Anbietern. Für Nuxt-Projekte heißt das: Secrets gehören ausschließlich in die serverseitige `runtimeConfig`, nie in `runtimeConfig.public` oder `VITE_*`-Variablen. Außerdem sollte jedes Team Keys rotieren können, ohne lange suchen zu müssen.

## Was ist passiert?

Am 21. Oktober 2026 hat Railway eine [Security Disclosure](https://blog.railway.com/p/security-disclosure-wednesday-october-21st) veröffentlicht. Ein unbefugter Dritter hatte Zugriff auf die Systeme, in denen Railway die Umgebungsvariablen seiner Kundinnen und Kunden speichert. Bei einem Teil davon kam der Angreifer auch an die entschlüsselten Inhalte: Datenbank-Zugänge, Registry-Credentials und vor allem API-Keys von KI-Anbietern. Railway vermutet als Motiv den Missbrauch von KI-Inferenz, also Rechenzeit auf fremde Kosten. Im [ausführlichen Incident Report](https://blog.railway.com/p/incident-report-october-security-incident) vom 10. November nennt Railway als Obergrenze rund 1,85 % der Workspaces. Berichten zufolge entstanden rund 740.000 US-Dollar an unberechtigten KI-Kosten.

Railway hat alle Deployments pausiert, die betroffenen KI-Anbieter informiert und allen Nutzerinnen und Nutzern geraten, **sämtliche vor dem 21. Oktober gespeicherten Variablen zu rotieren**. Das gilt auch für Accounts, die nicht nachweislich betroffen waren.

Railway ist kein Einzelfall: Schon im April 2026 hatte ein Vorfall bei Vercel gezeigt, dass Hosting-Plattformen ein attraktives Ziel sind. Für Nuxt-Teams, die auf Railway, Vercel, Netlify oder einer anderen PaaS deployen, ist das ein guter Anlass, den eigenen Umgang mit Secrets zu prüfen.

## Die wichtigste Regel: Server-Secrets bleiben auf dem Server

Nuxt trennt Konfiguration sauber in zwei Welten. Alles, was direkt in `runtimeConfig` steht, ist **nur auf dem Server** verfügbar. Nur was unter `runtimeConfig.public` steht, wird in den HTML-Payload geschrieben und landet damit im Browser:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  runtimeConfig: {
    // Nur serverseitig: niemals im Browser sichtbar
    openaiApiKey: '',
    databaseUrl: '',
    public: {
      // Landet im Client: nur unkritische Werte!
      apiBase: '/api',
      sentryDsn: '',
    },
  },
})
```

Die Werte werden zur Laufzeit über Umgebungsvariablen mit `NUXT_`-Präfix überschrieben: `NUXT_OPENAI_API_KEY` befüllt `openaiApiKey`, `NUXT_PUBLIC_API_BASE` befüllt `public.apiBase`. Die Defaults in der `nuxt.config.ts` bleiben dabei leer. So landet kein Key im Git-Repository und keiner im Build-Artefakt.

Typische Fehler, die wir in Code-Reviews immer wieder sehen:

- **Secret unter `public` abgelegt**, weil ein Composable im Client „mal eben" darauf zugreifen sollte. Damit steht der Key im Seitenquelltext.
- **`VITE_`-Präfix für Secrets** in reinen Vite-Vue-Projekten: Alles mit `VITE_` wird beim Build fest ins JavaScript-Bundle geschrieben. `import.meta.env.VITE_OPENAI_KEY` ist ein öffentlicher Key.
- **Secret zur Build-Zeit eingebacken**, etwa per `process.env.MY_KEY` direkt in der Config. Dann steckt der Wert im `.output`-Verzeichnis, in Docker-Images und in Build-Caches.

## KI-Calls über eine Server-Route proxyen

Gerade KI-Keys waren beim Railway-Leak das Hauptziel, und gerade sie werden in Vue-Apps gern direkt aus dem Browser verwendet. Mit Nitro ist der saubere Weg in Nuxt nur wenige Zeilen lang:

```ts
// server/api/chat.post.ts
export default defineEventHandler(async (event) => {
  const { openaiApiKey } = useRuntimeConfig(event)
  const { messages } = await readBody(event)

  // Hier gehören Auth-Check und Rate-Limiting hin!
  return $fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: { Authorization: `Bearer ${openaiApiKey}` },
    body: { model: 'gpt-5.5', messages },
  })
})
```

Im Client ruft die Komponente dann nur noch `/api/chat` auf, und der Key verlässt den Server nie. Ein angenehmer Nebeneffekt: An dieser einen Stelle lassen sich Authentifizierung, Rate-Limits und Kosten-Monitoring zentral einbauen. Wer kein Nuxt nutzt, kann dasselbe Muster mit einer kleinen Serverless-Funktion oder einem Backend-for-Frontend umsetzen.

## Was sich nicht wegkonfigurieren lässt: Rotation

So sauber `runtimeConfig` auch ist: Der Railway-Vorfall betraf Secrets, die korrekt serverseitig gespeichert waren. Gegen einen Einbruch bei der Plattform selbst hilft keine Nuxt-Option. Entscheidend ist dann, wie schnell ein Team reagieren kann:

1. **Inventar führen:** Welche Keys nutzt das Projekt, bei welchem Anbieter, in welchen Umgebungen? Eine `.env.example` mit allen `NUXT_*`-Variablen (ohne Werte) ist ein guter Anfang.
2. **Keys mit minimalen Rechten** und, wo möglich, mit Ausgabe-Limits anlegen. Bei KI-Anbietern begrenzen Budget-Limits pro Key den Schaden spürbar.
3. **Separate Keys pro Umgebung:** Preview-Deployments brauchen keinen Produktions-Key.
4. **Rotation üben:** Weil `runtimeConfig` zur Laufzeit gelesen wird, reicht in Nuxt meist ein Neustart mit neuer Umgebungsvariable, ohne neuen Build. Das sollte man einmal ausprobiert haben, bevor man es im Ernstfall braucht.
5. **Secret Scanning aktivieren:** GitHub erkennt inzwischen auch API-Keys gängiger KI-Anbieter, falls doch einmal einer in einem Commit landet.

## Was bedeutet das für Vue- und Nuxt-Entwickler?

Der Railway-Leak zeigt zwei Ebenen. Auf die erste haben Teams direkten Einfluss: Ein Key, der im Client-Bundle oder im Payload landet, ist nicht „versteckt", sondern öffentlich, und das ganz ohne Plattform-Hack. Nuxt macht die richtige Trennung mit `runtimeConfig` und Server-Routen leicht. Auf der zweiten Ebene ist man selbst bei sauberer Konfiguration von seinen Dienstleistern abhängig. Hier hilft nur Vorbereitung: wenige Keys, eng begrenzte Rechte und eine Rotation, die in Minuten statt in Tagen erledigt ist. Wer auf Railway deployt und das noch nicht getan hat, sollte jetzt alle Variablen rotieren, die vor dem 21. Oktober 2026 gespeichert waren.

## Quellen & Weiterführende Links

- 📰 [Railway Security Disclosure vom 21. Oktober 2026](https://blog.railway.com/p/security-disclosure-wednesday-october-21st)
- 📰 [Railway Incident Report zum Oktober-Vorfall](https://blog.railway.com/p/incident-report-october-security-incident)
- 📚 [Nuxt Docs: Runtime Config](https://nuxt.com/docs/guide/going-further/runtime-config)
- 📚 [Vite Docs: Env Variables and Modes](https://vite.dev/guide/env-and-mode)
- 📚 [Unser Artikel: CSP Nonce in Nuxt](/artikel/csp-nonce-in-nuxt-inline-scripts-sicher-erlauben/)
- 🎓 **Workshops & Kurse**:
  - [Nuxt.js 3 Intensiv-Schulung](https://workshops.de/seminare-schulungen-kurse/nuxt-js-3-intensiv-workshop): Rendering-Modi, Server-Routen mit Nitro und Runtime Config praxisnah in einem realen Projekt
  - [Vue.js & TypeScript Intensiv-Schulung](https://workshops.de/seminare-schulungen-kurse/vuejs-typescript): solide Grundlagen für sichere Vue-Anwendungen
