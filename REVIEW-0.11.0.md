# LovAI 0.11.6 – granskningsstatus

Datum: 2026-12-29

## Paketkontroller

- 40 PHP-filer passerade `php -l`.
- 3 JavaScript-filer passerade `node --check`.
- ZIP-arkivet innehåller 91 poster och klarade integritetskontrollen.
- Plugin-header och `LOVAI_VERSION` anger båda 0.11.6.

## Ändringar som granskats i 0.11.6

1. Sparringträning använder fallback till `substr()` när `mb_substr()` saknas.
2. SectionIndex kontrollerar att databastabellen faktiskt skapats innan databasversionen markeras som installerad. Om installationen misslyckas försöker initieringen igen vid nästa laddning.
3. Rate limiter returnerar HTTP 503 om räknarvärdet inte kan läsas, i stället för att behandla ett misslyckat databasresultat som noll.
4. Tidigare kontrollerad RAG/WebScan-textklippning har fallback för miljöer utan mbstring på de granskade kodvägarna.

## Begränsningar

Detta är statiska kontroller. Ingen fungerande WordPress-/MySQL-testmiljö eller externa API-nycklar finns tillgängliga i den här körningen. Aktivering, databasmigrering i drift, REST-flöden, schemalagda jobb, Lovdata-import och verkliga AI-anrop är därför inte godkända genom integrationstest.

WebScan innehåller fortfarande flera mbstring-anrop och dess aktiveringskod kräver uttryckligen PHP-tillägget mbstring. LovAI:s sparringträning och de granskade LovAI/RAG-vägarna har fallback, men hela WebScan-modulen ska inte beskrivas som mbstring-oberoende.

## GitHub

Vid senaste verifierade kontroll innehöll repot inte pluginets fullständiga källkod. En grön syntax-workflow i det repo:t kan därför inte användas som bevis för att hela pluginet fungerar.

## 0.11.7 – multisite uninstall review

A local 0.11.7 package review found that LovAI's uninstall routine checked only site-active plugins before invoking the bundled WebScan uninstall routine. On multisite, this could miss a network-activated standalone WebScan plugin. The check now also includes `active_sitewide_plugins`.

Local verification on the 0.11.7 package:
- 40 PHP files passed `php -l`.
- 3 JavaScript files passed `node --check`.
- A focused PHP stub test confirmed the network-active WebScan guard skips the bundled uninstall routine.
- ZIP integrity check passed.

This remains static/local testing, not a live WordPress multisite integration test. The complete plugin source is still not present in this GitHub repository, so the repository's Actions workflow does not validate this ZIP.
