# LovAI 0.11.0 – reviewstatus

Datum: 2026-12-29  
Granskad fil: användarens uppladdade `lovai-0.11.0.zip`

## Lokala kontroller

- 40 PHP-filer passerade `php -l`.
- 3 JavaScript-filer passerade `node --check`.
- ZIP-arkivet kunde listas och extraheras.
- Detta verifierar syntax och arkivintegritet, inte WordPress-drift.

## Fynd från statisk granskning

1. **Lovdata API-adress:** importören bygger nedladdningsadressen från inställningen `lovdata_api_url` och skickar den sparade API-nyckeln som `X-API-Key`. Begränsa värdnamnet till godkända Lovdata-hostnamn innan nyckeln skickas.
2. **Rate limiting:** räknaren i `src/Security/RateLimiter.php` använder separata cache-/transientläsningar och skrivningar utan atomisk inkrementering. Samtidiga anrop kan därför överskrida gränsen.
3. **REST:** `/chat`, `/search` och `/laws` har publik `permission_callback`; handlers kräver REST-nonce. Nonce är CSRF-skydd och inte autentisering. Publik användning verkar avsiktlig, men behöver driftsskydd (WAF/servergränser) och tester.
4. **Testprotokoll:** den medföljande `TEST-REPORT.md` anger version 0.5.0, trots att huvudfilen anger 0.11.0. Dess historiska testpåståenden ska inte automatiskt räknas som tester av 0.11.0.
5. **Integrationstest saknas:** ingen komplett WordPress-testmiljö eller automatiserad integrationstestsvit ingår i det granskade paketet. Aktivering, databasschema, REST, corpus-import, Gutenberg och externa AI-anrop är därför inte verifierade.

## GitHub-status vid granskningen

Repository `Henderfotter/Lovai` innehåller endast en kort README och en CI-workflow. CI-run `52452543866` lyckades, men workflowen kör bara PHP- och JavaScript-syntaxkontroller på repositoryts befintliga filer. Pluginpaketet 0.11.0 ingår inte i repot vid denna kontroll. Den gröna CI-statusen bevisar därför inte att LovAI-pluginet byggs eller fungerar.

## Slutsats

**Inte produktionsgodkänt ännu.** Nästa tekniska steg är att föra in hela pluginets källkod i repot, åtgärda API-nyckelns destinationskontroll och rate limiting, uppdatera testprotokollet samt lägga till riktiga WordPress-integrationstester.
