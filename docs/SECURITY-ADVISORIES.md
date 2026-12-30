# Security advisories – prompto

> **Aggiornamento automatico del 2026-10-26:** lockfile rianalizzati sul branch principale (commit `6b8f752`). 112 voci su 112 risultano **risolte** (la versione vulnerabile non è più presente nei lockfile: pacchetto aggiornato a una versione non affetta oppure rimosso); nessuna voce resta aperta. Lo stato di ogni voce qui sotto è aggiornato a questa data; le altre informazioni (versione installata, gravità, fonti) si riferiscono al controllo originario del 2026-10-24.

> **Aggiornamento automatico del 2026-10-31:** rilevate **2 nuove vulnerabilità** di gravità ALTA verificate (GHSA + NVD + advisory del progetto): `follow-redirects` 1.16.1 (prod, `client/package-lock.json`, `package-lock.json`): GHSA-mrwp-f3q8-3g9p, corretta in **1.16.2**; `joi` 18.3.0 (dev, `package-lock.json`): GHSA-4528-x5fx-h6hg, corretta in **18.3.1**. Le altre voci non sono cambiate.

> **Aggiornamento automatico del 2026-12-01:** rilevata **una nuova vulnerabilità** di gravità ALTA o CRITICA verificata (GHSA + NVD + advisory del progetto): `cross-spawn` 7.0.6 (dev, `client/package-lock.json`, `package-lock.json`): GHSA-ghv9-86vm-4v8m / CVE-2026-137199 (CVSS 9.2), corrette in **7.1.0**. La vulnerabilità di `cross-spawn` riguarda solo l'esecuzione su Windows. Nessun'altra voce è cambiata.

> **Aggiornamento automatico del 2026-12-02:** rilevate **17 nuove vulnerabilità** di gravità ALTA o CRITICA verificate (GitHub Advisory Database + NVD): `tar` 7.5.22 (dev, `package-lock.json`): 17 advisory (CVSS 7.1–7.2, elenco nel dettaglio), corrette in **8.0.2**. Le vulnerabilità di `tar` sono sfruttabili solo estraendo o elaborando archivi tar non fidati. Nessun'altra voce è cambiata.

> **Aggiornamento automatico del 2026-12-03:** rilevate **2 nuove vulnerabilità** di gravità ALTA o CRITICA verificate (GitHub Advisory Database + NVD): `tar` 7.5.22 (dev, `package-lock.json`): GHSA-9hmx-4f52-v64x / CVE-2026-140231 (CVSS 7.1), GHSA-xm6h-2993-3ch9 / CVE-2026-140230 (CVSS 7.1), corrette in **8.0.0**. Le vulnerabilità di `tar` sono sfruttabili solo estraendo o elaborando archivi tar non fidati. Nessun'altra voce è cambiata.

> **Aggiornamento automatico del 2026-12-04:** rilevata **una nuova vulnerabilità** di gravità ALTA verificata (GitHub Advisory Database + NVD): `cross-spawn` 7.0.6 (dev, `client/package-lock.json`, `package-lock.json`): GHSA-m6qr-m48x-3xhh / CVE-2026-137198 (CVSS 8.3), corretta in **7.1.0**. La vulnerabilità di `cross-spawn` riguarda solo l'esecuzione su Windows tramite `cmd.exe` con argomenti non fidati. Nessun'altra voce è cambiata.

> **Aggiornamento automatico del 2026-12-06:** rilevate **2 nuove vulnerabilità** di gravità ALTA o CRITICA verificate (GitHub Advisory Database + NVD): `tar` 7.5.22 (dev, `package-lock.json`): GHSA-9239-v992-p74f / CVE-2026-140229 (CVSS 7.1), corretta in **8.0.0**; `cross-spawn` 7.0.6 (dev, `client/package-lock.json`, `package-lock.json`): GHSA-w3gc-668g-rf8f / CVE-2026-137197 (CVSS 8.1), corretta in **7.1.1**. Le vulnerabilità di `tar` sono sfruttabili solo estraendo o elaborando archivi tar non fidati. La vulnerabilità di `cross-spawn` riguarda solo l'esecuzione su Windows tramite `cmd.exe` con argomenti non fidati. Nessun'altra voce è cambiata.

> **Aggiornamento automatico del 2026-12-08:** rilevate **2 nuove vulnerabilità** di gravità ALTA o CRITICA verificate (GitHub Advisory Database + NVD): `tar` 7.5.22 (dev, `package-lock.json`): GHSA-343g-5v7x-x325 / CVE-2026-140118 (CVSS 7.1), GHSA-5qxq-cgm8-6j7r / CVE-2026-140119 (CVSS 7.1), corrette in **8.0.0**. Le vulnerabilità di `tar` sono sfruttabili solo estraendo o elaborando archivi tar non fidati. Nessun'altra voce è cambiata.

> **Aggiornamento automatico del 2026-12-11:** riletti anche i workflow CI (`.github/workflows`). Rilevate **4 vulnerabilità** di gravità ALTA verificate (advisory ufficiale Node.js del 9 dicembre 2026 + NVD + CVE.org) sul runtime `node` 24.18.0 (dev, CI): CVE-2026-143941 (CVSS 7.5), CVE-2026-143942 (CVSS 7.5), CVE-2026-143943 (CVSS 7.4) e CVE-2026-143948 (CVSS 7.5), corrette in **24.24.0** (linea 24.x). Le altre voci non sono cambiate.
> **Aggiornamento automatico del 2026-12-12:** rilevata **una nuova vulnerabilità** CRITICA verificata (GitHub Security Advisory + NVD + catalogo CISA KEV, aggiunta il 2026-12-11): GHSA-p4f5-76q4-ffq7 / CVE-2026-140097 (CVSS 9.1), RCE sul dev server di `vite`. Versioni installate e correzioni: `vite` 6.4.5 → **6.4.6**. Nessun'altra voce è cambiata.
> **Aggiornamento automatico del 2026-12-24:** rilevate **1 nuova vulnerabilità** di gravità ALTA verificate (GitHub Advisory Database + NVD): `axios` 1.20.0 (prod, `client/package-lock.json`, `package-lock.json (dev)`): GHSA-6746-99mh-37fc / CVE-2026-139876, corretta in **1.21.0**. Le altre voci non sono cambiate.

> **Aggiornamento automatico del 2026-12-30:** rilevate **2 nuove vulnerabilità** di gravità ALTA verificate su fonti ufficiali: `js-yaml` (2). Dettagli nel riepilogo e nelle nuove sezioni in fondo al file.

Ultimo controllo: **2026-12-30** (prima analisi: 2026-10-24; analisi automatica dipendenze npm da lockfile).
Criteri: solo vulnerabilità con CVSS ≥ 7 o presenti nel catalogo CISA KEV, che colpiscono la versione esatta installata nel lockfile, con fix disponibile, verificate su almeno due fonti ufficiali (GitHub Advisory Database + NVD e/o advisory del progetto).

Legenda ambito: **prod** = dipendenza di runtime; **dev** = solo sviluppo/build.


## Riepilogo

| Pacchetto | Versione installata | Ambito | N. advisory | Gravità max | Versione corretta minima | Stato |
|---|---|---|---|---|---|---|
| `js-yaml` | 4.3.2 | dev | 1 | ALTA (7.5) | 4.3.3 | aperto |
| `js-yaml` | 4.3.2 | prod | 1 | ALTA (7.5) | 4.3.3 | aperto |
| `axios` | 1.20.0 | prod | 1 | ALTA (8.2) | 1.21.0 | aperto |
| `vite` | 6.4.5 | dev | 1 | CRITICA (9.1) · KEV | 6.4.6 | aperto |
| `node` (runtime Node.js) | 24.18.0 | dev | 4 | ALTA (7.5) | 24.24.0 | aperto |
| `proxy-addr` | 2.0.7 | prod | 1 | CRITICA (9.1) | 2.0.8 | risolto (2026-10-26) – ora 2.0.8 |
| `axios` | 1.13.2 | prod | 14 | ALTA (8.7) | 1.20.0 | risolto (2026-10-26) – ora 1.20.0 |
| `form-data` | 4.0.5 | prod | 1 | ALTA (8.7) | 4.0.6 | risolto (2026-10-26) – ora 4.0.6 |
| `multer` | 2.0.2 | prod | 7 | ALTA (8.7) | 2.5.0 | risolto (2026-10-26) – ora 2.5.0 |
| `builder-util-runtime` | 9.3.1 | prod | 1 | ALTA (8.2) | 9.7.0 | risolto (2026-10-26) – ora 9.7.0 |
| `body-parser` | 1.20.4 | prod | 1 | ALTA (7.5) | 1.20.9 | risolto (2026-10-26) – ora 1.20.9 |
| `compression` | 1.8.1 | prod | 1 | ALTA (7.5) | 1.8.2 | risolto (2026-10-26) – ora 1.8.2 |
| `js-yaml` | 4.1.1 | prod | 3 | ALTA (7.5) | 4.3.2 | risolto (2026-10-26) – ora 4.3.2 |
| `path-to-regexp` | 0.1.12 | prod | 1 | ALTA (7.5) | 0.1.13 | risolto (2026-10-26) – ora 0.1.13 |
| `uuid` | 11.1.0 | prod | 1 | ALTA (7.5) | 11.1.1 | risolto (2026-10-26) – ora 11.1.1 |
| `shell-quote` | 1.8.3 | dev | 2 | CRITICA (9.2) | 1.9.0 | risolto (2026-10-26) – ora 1.12.0 |
| `tar` | 6.2.1 | dev | 9 | CRITICA (9.2) | 7.5.21 | risolto (2026-10-26) – ora 7.5.22 |
| `flatted` | 3.3.3 | dev | 2 | ALTA (8.9) | 3.4.2 | risolto (2026-10-26) – ora 3.4.4 |
| `rollup` | 4.53.3 | dev | 1 | ALTA (8.8) | 4.59.0 | risolto (2026-10-26) – ora 4.65.0 |
| `@isaacs/brace-expansion` | 5.0.0 | dev | 1 | ALTA (8.7) | 5.0.1 | risolto (2026-10-26) – rimosso |
| `@xmldom/xmldom` | 0.8.11 | dev | 13 | ALTA (8.7) | 0.8.15 | risolto (2026-10-26) – ora 0.8.15 |
| `joi` | 18.0.2 | dev | 1 | ALTA (8.7) | 18.2.6 | risolto (2026-10-26) – ora 18.3.0 |
| `minimatch` | 10.1.1 | dev | 3 | ALTA (8.7) | 10.2.3 | risolto (2026-10-26) – ora 3.1.5, 5.1.9, 9.0.9, 10.2.6 |
| `minimatch` | 3.1.2 | dev | 3 | ALTA (8.7) | 3.1.4 | risolto (2026-10-26) – ora 3.1.5, 5.1.9, 9.0.9, 10.2.6 |
| `minimatch` | 5.1.6 | dev | 3 | ALTA (8.7) | 5.1.8 | risolto (2026-10-26) – ora 3.1.5, 5.1.9, 9.0.9, 10.2.6 |
| `minimatch` | 9.0.5 | dev | 3 | ALTA (8.7) | 9.0.7 | risolto (2026-10-26) – ora 3.1.5, 5.1.9, 9.0.9, 10.2.6 |
| `source-map-js` | 1.2.1 | dev | 1 | ALTA (8.7) | 1.2.2 | risolto (2026-10-26) – ora 1.2.2 |
| `electron` | 39.2.6 | dev | 13 | ALTA (8.3) | 42.11.16 | risolto (2026-10-26) – ora 44.9.1 |
| `nanoid` | 3.3.11 | dev | 3 | ALTA (8.2) | 3.3.18 | risolto (2026-10-26) – ora 3.3.20 |
| `vite` | 6.4.1 | dev | 3 | ALTA (8.2) | 6.4.4 | risolto (2026-10-26) – ora 6.4.5 |
| `lodash` | 4.17.21 | dev | 1 | ALTA (8.1) | 4.18.0 | risolto (2026-10-26) – ora 4.18.1 |
| `app-builder-lib` | 26.0.12 | dev | 1 | ALTA (7.8) | 26.15.0 | risolto (2026-10-26) – ora 26.18.0 |
| `brace-expansion` | 1.1.12 | dev | 5 | ALTA (7.7) | 1.1.20 | risolto (2026-10-26) – ora 1.1.21, 2.1.7, 5.0.12 |
| `brace-expansion` | 2.0.2 | dev | 5 | ALTA (7.7) | 2.1.6 | risolto (2026-10-26) – ora 1.1.21, 2.1.7, 5.0.12 |
| `ip-address` | 10.1.0 | dev | 1 | ALTA (7.7) | 10.3.1 | risolto (2026-10-26) – rimosso |
| `tmp` | 0.2.5 | dev | 1 | ALTA (7.7) | 0.2.6 | risolto (2026-10-26) – ora 0.2.7 |
| `browserslist` | 4.28.1 | dev | 2 | ALTA (7.5) | 4.28.7 | risolto (2026-10-26) – ora 4.29.4 |
| `picomatch` | 2.3.1 | dev | 1 | ALTA (7.5) | 2.3.2 | risolto (2026-10-26) – ora 2.3.2, 4.0.7 |
| `picomatch` | 4.0.3 | dev | 1 | ALTA (7.5) | 4.0.4 | risolto (2026-10-26) – ora 2.3.2, 4.0.7 |
| `postcss` | 8.5.6 | dev | 2 | ALTA (7.5) | 8.5.18 | risolto (2026-10-26) – ora 8.5.31 |
| `follow-redirects` | 1.16.1 | prod | 1 | ALTA (8.2) | 1.16.2 | aperto |
| `joi` | 18.3.0 | dev | 1 | ALTA (7.5) | 18.3.1 | aperto |
| `cross-spawn` | 7.0.6 | dev | 3 | CRITICA (9.2) | 7.1.1 | aperto |
| `tar` | 7.5.22 | dev | 22 | ALTA (7.2) | 8.0.2 | aperto |

## Dettaglio

### `vite` 6.4.5 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `vite` almeno a **6.4.6** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test. Nel frattempo non esporre il dev server alla rete (evitare `--host`/`server.host`).

- **GHSA-p4f5-76q4-ffq7** / CVE-2026-140097 — gravità CRITICA (CVSS 9.1 v4.0) · presente nel catalogo CISA KEV (aggiunta 2026-12-11)
  - Problema: Vite: esecuzione di codice remoto tramite il modulo virtuale `__vite-browser-external` (identificatori di modulo derivati dall'URL inseriti senza escaping)
  - Impatto: un attaccante remoto non autenticato che raggiunge il dev server di Vite può leggere file locali fuori dalla cartella consentita ed eseguire codice arbitrario nel processo del dev server. Colpisce solo chi espone il dev server alla rete (`--host` / `server.host`); non riguarda i file statici già compilati serviti in produzione. Sfruttamento attivo segnalato da CISA.
  - Versione corretta: 6.4.6
  - Fonti verificate: [GHSA](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-140097)
  - Rilevata il: 2026-12-12
  - Stato: aperto

### `node` (runtime Node.js) 24.18.0 (dev)

File: `.github/workflows/build.yml` (`node-version: '24.18.0'`, Node.js usato dalla CI)

**Azione consigliata:** aggiornare `node-version` a **24.24.0 o successiva** nel workflow indicato e rieseguire la CI. Il rischio concreto dipende dalle funzioni usate (HTTP/2 `respondWithFD()`, TLS con certificati client, client verso IPv6 letterali, parsing di chiavi PEM non attendibili). Il rilascio di sicurezza Node.js del 2026-12-09 corregge anche 13 vulnerabilità di gravità media e 1 bassa.

- **CVE-2026-143941** — gravità ALTA (CVSS 7.5, NVD)
  - Problema: HTTP/2: use-after-free di una lettura file in corso quando uno stream `respondWithFD()` viene resettato (crash remoto)
  - Impatto: Denial of Service: un client HTTP/2 remoto e non autenticato può far andare in crash (segmentation fault) un server Node.js che risponde con `stream.respondWithFD()`, resettando lo stream mentre la lettura del file è ancora in corso. Riguarda solo le applicazioni che usano HTTP/2 con `respondWithFD()`.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143941) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143941)
  - Rilevata il: 2026-12-11
  - Stato: aperto

- **CVE-2026-143942** — gravità ALTA (CVSS 7.5, NVD)
  - Problema: TLS: dopo una rinegoziazione con un altro certificato client `authorized` resta `true` anche se il certificato non è attendibile
  - Impatto: Impersonificazione: su un server TLS configurato con `requestCert`, `ca` e `rejectUnauthorized: false` che si fida di `socket.authorized`, un client già autenticato può rinegoziare presentando il certificato di un'altra identità emesso da una CA non attendibile ed essere comunque riconosciuto come autorizzato. Riguarda solo i server che terminano TLS in Node.js con autenticazione a certificato client.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143942) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143942)
  - Rilevata il: 2026-12-11
  - Stato: aperto

- **CVE-2026-143943** — gravità ALTA (CVSS 7.4, NVD)
  - Problema: Correzione incompleta di CVE-2026-106072: un IPv6 tra parentesi quadre salta il controllo degli IP SAN, quindi un certificato con solo nome DNS autentica un endpoint IPv6
  - Impatto: Intercettazione del traffico: un attaccante in grado di presentare un certificato con solo nome DNS (tipicamente emesso da una CA privata o interna) può impersonare un server raggiunto tramite un indirizzo IPv6 tra parentesi quadre (es. `[::1]`) con `https.request()` o `tls.connect()` e leggere o modificare il traffico. Riguarda i client Node.js che si collegano a indirizzi IPv6 letterali.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143943) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143943)
  - Rilevata il: 2026-12-11
  - Stato: aperto

- **CVE-2026-143948** — gravità ALTA (CVSS 7.5, NVD)
  - Problema: crypto: una chiave pubblica PEM con intestazioni Proc-Type/DEK-Info fa leggere a OpenSSL una passphrase da stdin/TTY e blocca l'event loop
  - Impatto: Denial of Service: se l'applicazione passa chiavi PEM non attendibili a `crypto.createPublicKey()`, `crypto.verify()`, `publicEncrypt()` e simili, una singola richiesta con una chiave appositamente costruita blocca l'intero processo. Riguarda solo le applicazioni che analizzano chiavi pubbliche fornite dall'esterno.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143948) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143948)
  - Rilevata il: 2026-12-11
  - Stato: aperto

### `proxy-addr` 2.0.7 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `proxy-addr` almeno a **2.0.8** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-jqcg-44mw-7w3h** / CVE-2026-90711 — gravità CRITICA (CVSS 9.1)
  - Problema: proxy-addr vulnerable to IP spoofing via IPv4-mapped IPv6 trust subnet
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 2.0.8
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-jqcg-44mw-7w3h) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-90711) · [Progetto](https://github.com/jshttp/proxy-addr/security/advisories/GHSA-jqcg-44mw-7w3h)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.0.8

### `axios` 1.13.2 (prod)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `axios` almeno a **1.20.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-35jp-ww65-95wh** / CVE-2026-44494 — gravità ALTA (CVSS 8.7)
  - Problema: axios Vulnerable to Full Man-in-the-Middle via Prototype Pollution Gadget in `config.proxy`
  - Impatto: Prototype pollution: input malevolo può alterare oggetti JavaScript e il comportamento dell’applicazione.
  - Versione corretta: 1.16.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-35jp-ww65-95wh) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44494) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-35jp-ww65-95wh)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-542g-h47m-68v8** / CVE-2026-101901 — gravità ALTA (CVSS 8.2)
  - Problema: Axios: Denial of Service via Unhandled 'error' Event in HTTP/2 ClientHttp2Session Initialization
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.20.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-542g-h47m-68v8) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-101901) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-542g-h47m-68v8)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-p92q-9vqr-4j8v** / CVE-2026-44487 — gravità ALTA (CVSS 8.2)
  - Problema: Axios: Proxy-Authorization Credential Leak to Origin Server Across HTTP-to-HTTPS Redirect in Axios Node.js HTTP Adapter
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 1.16.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-p92q-9vqr-4j8v) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44487) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-p92q-9vqr-4j8v)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-43fc-jf86-j433** / CVE-2026-25639 — gravità ALTA (CVSS 7.5)
  - Problema: Axios is Vulnerable to Denial of Service via __proto__ Key in mergeConfig
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.13.5
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-43fc-jf86-j433) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-25639) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-43fc-jf86-j433)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-62hf-57xw-28j9** / CVE-2026-42039 — gravità ALTA (CVSS 7.5)
  - Problema: Axios: unbounded recursion in toFormData causes DoS via deeply nested request data
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.15.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-62hf-57xw-28j9) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-42039) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-62hf-57xw-28j9)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-777c-7fjr-54vf** / CVE-2026-44488 — gravità ALTA (CVSS 7.5)
  - Problema: Allocation of Resources Without Limits or Throttling in Axios
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 1.16.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-777c-7fjr-54vf) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44488) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-777c-7fjr-54vf)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-hfxv-24rg-xrqf** / CVE-2026-44496 — gravità ALTA (CVSS 7.5)
  - Problema: Axios: Regular Expression Denial of Service (ReDoS) via Cookie Name Injection
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.16.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-hfxv-24rg-xrqf) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44496) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-hfxv-24rg-xrqf)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-j5f8-grm9-p9fc** / CVE-2026-44486 — gravità ALTA (CVSS 7.5)
  - Problema: Axios: Proxy-Authorization header leaks to redirect target when proxy is re-evaluated to direct connection
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 1.16.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-j5f8-grm9-p9fc) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44486) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-j5f8-grm9-p9fc)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-6chq-wfr3-2hj9** / CVE-2026-42035 — gravità ALTA (CVSS 7.4)
  - Problema: Axios: Header Injection via Prototype Pollution
  - Impatto: Prototype pollution: input malevolo può alterare oggetti JavaScript e il comportamento dell’applicazione.
  - Versione corretta: 1.15.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-6chq-wfr3-2hj9) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-42035) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-6chq-wfr3-2hj9)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-pf86-5x62-jrwf** / CVE-2026-42033 — gravità ALTA (CVSS 7.4)
  - Problema: Axios: Prototype Pollution Gadgets - Response Tampering, Data Exfiltration, and Request Hijacking
  - Impatto: Prototype pollution: input malevolo può alterare oggetti JavaScript e il comportamento dell’applicazione.
  - Versione corretta: 1.15.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-pf86-5x62-jrwf) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-42033) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-pf86-5x62-jrwf)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-q8qp-cvcw-x6jj** / CVE-2026-42264 — gravità ALTA (CVSS 7.4)
  - Problema: Axios has prototype pollution read-side gadgets in HTTP adapter that allow credential injection and request hijacking
  - Impatto: Prototype pollution: input malevolo può alterare oggetti JavaScript e il comportamento dell’applicazione.
  - Versione corretta: 1.15.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-q8qp-cvcw-x6jj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-42264) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-q8qp-cvcw-x6jj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-pmwg-cvhr-8vh7** / CVE-2026-42043 — gravità ALTA (CVSS 7.2)
  - Problema: Axios: Incomplete Fix for CVE-2025-62718 — NO_PROXY Protection Bypassed via RFC 1122 Loopback Subnet (127.0.0.0/8) in Axios 1.15.0
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 1.15.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-pmwg-cvhr-8vh7) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-42043) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-pmwg-cvhr-8vh7)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-3g43-6gmg-66jw** / CVE-2026-44495 — gravità ALTA (CVSS 7.0)
  - Problema: axios Vulnerable to Credential Theft and Response Hijacking via Prototype Pollution Gadget in Config Merge
  - Impatto: Prototype pollution: input malevolo può alterare oggetti JavaScript e il comportamento dell’applicazione.
  - Versione corretta: 1.15.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3g43-6gmg-66jw) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44495) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-3g43-6gmg-66jw)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0
- **GHSA-3pq3-5fj3-cg6v** / CVE-2026-101898 — gravità ALTA (CVSS 7.0)
  - Problema: Axios: HTTP/2 adapter bypasses configured DNS lookup and proxy controls
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 1.20.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3pq3-5fj3-cg6v) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-101898) · [Progetto](https://github.com/axios/axios/security/advisories/GHSA-3pq3-5fj3-cg6v)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.0

### `form-data` 4.0.5 (prod)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `form-data` almeno a **4.0.6** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-hmw2-7cc7-3qxx** / CVE-2026-12143 — gravità ALTA (CVSS 8.7)
  - Problema: form-data: CRLF injection in form-data via unescaped multipart field names and filenames
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 4.0.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-hmw2-7cc7-3qxx) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12143) · [Progetto](https://github.com/form-data/form-data/security/advisories/GHSA-hmw2-7cc7-3qxx)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.0.6

### `multer` 2.0.2 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `multer` almeno a **2.5.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-5528-5vmv-3xc2** / CVE-2026-3520 — gravità ALTA (CVSS 8.7)
  - Problema: Multer Vulnerable to Denial of Service via Uncontrolled Recursion
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-5528-5vmv-3xc2) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-3520) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-5528-5vmv-3xc2)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0
- **GHSA-v52c-386h-88mc** / CVE-2026-2359 — gravità ALTA (CVSS 8.7)
  - Problema: Multer vulnerable to Denial of Service via resource exhaustion
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-v52c-386h-88mc) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-2359) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-v52c-386h-88mc)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0
- **GHSA-xf7r-hgr6-v32p** / CVE-2026-3304 — gravità ALTA (CVSS 8.7)
  - Problema: Multer vulnerable to Denial of Service via incomplete cleanup
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-xf7r-hgr6-v32p) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-3304) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-xf7r-hgr6-v32p)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0
- **GHSA-535w-7cp7-47q4** / CVE-2026-82333 — gravità ALTA (CVSS 7.5)
  - Problema: multer vulnerable to Denial of Service via oversized array index in field names
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.3.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-535w-7cp7-47q4) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82333) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-535w-7cp7-47q4)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0
- **GHSA-72gw-mp4g-v24j** / CVE-2026-5079 — gravità ALTA (CVSS 7.5)
  - Problema: Multer vulnerable to Denial of Service via deeply nested field names
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.2.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-72gw-mp4g-v24j) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-5079) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-72gw-mp4g-v24j)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0
- **GHSA-q7qp-rjg7-q26m** / CVE-2026-113872 — gravità ALTA (CVSS 7.5)
  - Problema: multer vulnerable to Denial of Service via a pending asynchronous fileFilter after request teardown
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.5.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-q7qp-rjg7-q26m) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113872) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-q7qp-rjg7-q26m)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0
- **GHSA-wc9g-mqfw-jrwm** / CVE-2026-77078 — gravità ALTA (CVSS 7.5)
  - Problema: multer vulnerable to Denial of Service via crafted multipart field names
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.3.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-wc9g-mqfw-jrwm) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77078) · [Progetto](https://github.com/expressjs/multer/security/advisories/GHSA-wc9g-mqfw-jrwm)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.5.0

### `builder-util-runtime` 9.3.1 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `builder-util-runtime` almeno a **9.7.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-p2f4-r6v6-j797** / CVE-2026-54673 — gravità ALTA (CVSS 8.2)
  - Problema: electron-updater: Cross-origin redirect leaks `PRIVATE-TOKEN` and mixed-case `Authorization` credentials in `builder-util-runtime`
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 9.7.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-p2f4-r6v6-j797) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-54673) · [Progetto](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-p2f4-r6v6-j797)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 9.7.0

### `body-parser` 1.20.4 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `body-parser` almeno a **1.20.9** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-27r3-jxmh-p828** / CVE-2026-111181 — gravità ALTA (CVSS 7.5)
  - Problema: body-parser vulnerable to Denial of Service via trailing bytes after a compressed request body
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.20.9
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-27r3-jxmh-p828) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-111181) · [Progetto](https://github.com/expressjs/body-parser/security/advisories/GHSA-27r3-jxmh-p828)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.20.9

### `compression` 1.8.1 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `compression` almeno a **1.8.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-vc2v-76pw-4v95** / CVE-2026-87776 — gravità ALTA (CVSS 7.5)
  - Problema: compression vulnerable to Denial of Service via memory leak on premature response close
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 1.8.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-vc2v-76pw-4v95) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87776) · [Progetto](https://github.com/expressjs/compression/security/advisories/GHSA-vc2v-76pw-4v95)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.8.2

### `js-yaml` 4.1.1 (prod)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `js-yaml` almeno a **4.3.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-2883-xcg3-v3hh** / CVE-2026-84375 — gravità ALTA (CVSS 7.5)
  - Problema: js-yaml: maxTotalMergeKeys does not limit CPU use for empty merge sources
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 4.3.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-2883-xcg3-v3hh) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84375) · [Progetto](https://github.com/nodeca/js-yaml/security/advisories/GHSA-2883-xcg3-v3hh)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.3.2
- **GHSA-52cp-r559-cp3m** / CVE-2026-59869 — gravità ALTA (CVSS 7.5)
  - Problema: js-yaml: YAML merge-key chains can force quadratic CPU consumption
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 4.3.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-52cp-r559-cp3m) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59869) · [Progetto](https://github.com/nodeca/js-yaml/security/advisories/GHSA-52cp-r559-cp3m)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.3.2
- **GHSA-5p4m-2wfm-xmqj** — gravità ALTA (CVSS 7.5)
  - Problema: JS-YAML: Quadratic CPU consumption in !!omap resolution (3.x and 4.x) — CVE-2026-59870 fix not backported
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 4.3.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-5p4m-2wfm-xmqj) · [Progetto](https://github.com/nodeca/js-yaml/security/advisories/GHSA-5p4m-2wfm-xmqj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.3.2

### `path-to-regexp` 0.1.12 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `path-to-regexp` almeno a **0.1.13** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-37ch-88jc-xwx2** / CVE-2024-45296, CVE-2026-4867 — gravità ALTA (CVSS 7.5)
  - Problema: path-to-regexp vulnerable to Regular Expression Denial of Service via multiple route parameters
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 0.1.13
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-37ch-88jc-xwx2) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-45296) · [Progetto](https://github.com/pillarjs/path-to-regexp/security/advisories/GHSA-37ch-88jc-xwx2)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.1.13

### `uuid` 11.1.0 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `uuid` almeno a **11.1.1** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-w5hq-g745-h8pq** / CVE-2026-41907, CVE-2026-41988 — gravità ALTA (CVSS 7.5)
  - Problema: uuid: Missing buffer bounds check in v3/v5/v6 when buf is provided
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 11.1.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-w5hq-g745-h8pq) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41907) · [Progetto](https://github.com/uuidjs/uuid/security/advisories/GHSA-w5hq-g745-h8pq)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 11.1.1

### `shell-quote` 1.8.3 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `shell-quote` almeno a **1.9.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-w7jw-789q-3m8p** / CVE-2026-9277 — gravità CRITICA (CVSS 9.2)
  - Problema: shell-quote quote() does not escape newlines in object .op values
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 1.8.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-w7jw-789q-3m8p) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9277) · [Progetto](https://github.com/ljharb/shell-quote/security/advisories/GHSA-w7jw-789q-3m8p)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.12.0
- **GHSA-395f-4hp3-45gv** / CVE-2026-13311 — gravità ALTA (CVSS 8.7)
  - Problema: shell-quote: Quadratic-complexity Denial of Service in `parse()` (CWE-407)
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.9.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-395f-4hp3-45gv) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13311) · [Progetto](https://github.com/ljharb/shell-quote/security/advisories/GHSA-395f-4hp3-45gv)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.12.0

### `tar` 6.2.1 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `tar` almeno a **7.5.21** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-23hp-3jrh-7fpw** / CVE-2026-59873 — gravità CRITICA (CVSS 9.2)
  - Problema: node-tar: Decompression/parse DoS via unlimited input
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 7.5.19
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-23hp-3jrh-7fpw) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59873) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-23hp-3jrh-7fpw)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-r6q2-hw4h-h46w** / CVE-2026-23950 — gravità ALTA (CVSS 8.8)
  - Problema: Race Condition in node-tar Path Reservations via Unicode Ligature Collisions on macOS APFS
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 7.5.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-r6q2-hw4h-h46w) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-23950) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-r6q2-hw4h-h46w)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-8x88-c5mf-7j5w** / CVE-2026-59874 — gravità ALTA (CVSS 8.7)
  - Problema: node-tar: Negative tar entry size causes infinite loop in archive replace
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 7.5.18
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-8x88-c5mf-7j5w) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59874) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-8x88-c5mf-7j5w)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-34x7-hfp2-rc4v** / CVE-2026-24842 — gravità ALTA (CVSS 8.2)
  - Problema: node-tar Vulnerable to Arbitrary File Creation/Overwrite via Hardlink Path Traversal
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 7.5.7
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-34x7-hfp2-rc4v) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-24842) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-34x7-hfp2-rc4v)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-8qq5-rm4j-mr97** / CVE-2026-23745 — gravità ALTA (CVSS 8.2)
  - Problema: node-tar is Vulnerable to Arbitrary File Overwrite and Symlink Poisoning via Insufficient Path Sanitization
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 7.5.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-8qq5-rm4j-mr97) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-23745) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-8qq5-rm4j-mr97)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-9ppj-qmqm-q256** / CVE-2026-31802 — gravità ALTA (CVSS 8.2)
  - Problema: node-tar Symlink Path Traversal via Drive-Relative Linkpath
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 7.5.11
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-9ppj-qmqm-q256) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-31802) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-9ppj-qmqm-q256)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-qffp-2rhf-9h96** / CVE-2026-29786 — gravità ALTA (CVSS 8.2)
  - Problema: tar has Hardlink Path Traversal via Drive-Relative Linkpath
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 7.5.10
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-qffp-2rhf-9h96) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-29786) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-qffp-2rhf-9h96)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-r292-9mhp-454m** / CVE-2026-73566 — gravità ALTA (CVSS 7.5)
  - Problema: node-tar: Uncontrolled recursion in mapHas/filesFilter allows uncatchable stack-overflow DoS via crafted long-path tar with member selection
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 7.5.21
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-r292-9mhp-454m) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73566) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-r292-9mhp-454m)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22
- **GHSA-83g3-92jg-28cx** / CVE-2026-26960 — gravità ALTA (CVSS 7.1)
  - Problema: Arbitrary File Read/Write via Hardlink Target Escape Through Symlink Chain in node-tar Extraction
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 7.5.8
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-83g3-92jg-28cx) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-26960) · [Progetto](https://github.com/isaacs/node-tar/security/advisories/GHSA-83g3-92jg-28cx)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 7.5.22

### `flatted` 3.3.3 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `flatted` almeno a **3.4.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-rf6f-7fwh-wjgh** / CVE-2026-33228 — gravità ALTA (CVSS 8.9)
  - Problema: Prototype Pollution via parse() in NodeJS flatted
  - Impatto: Prototype pollution: input malevolo può alterare oggetti JavaScript e il comportamento dell’applicazione.
  - Versione corretta: 3.4.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-rf6f-7fwh-wjgh) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33228) · [Progetto](https://github.com/WebReflection/flatted/security/advisories/GHSA-rf6f-7fwh-wjgh)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.4.4
- **GHSA-25h7-pfq9-p65f** / CVE-2026-32141 — gravità ALTA (CVSS 7.5)
  - Problema: flatted vulnerable to unbounded recursion DoS in parse() revive phase
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 3.4.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-25h7-pfq9-p65f) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-32141) · [Progetto](https://github.com/WebReflection/flatted/security/advisories/GHSA-25h7-pfq9-p65f)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.4.4

### `rollup` 4.53.3 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `rollup` almeno a **4.59.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-mw96-cpmx-2vgc** / CVE-2026-27606 — gravità ALTA (CVSS 8.8)
  - Problema: Rollup 4 has Arbitrary File Write via Path Traversal
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 4.59.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mw96-cpmx-2vgc) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27606) · [Progetto](https://github.com/rollup/rollup/security/advisories/GHSA-mw96-cpmx-2vgc)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.65.0

### `@isaacs/brace-expansion` 5.0.0 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `@isaacs/brace-expansion` almeno a **5.0.1** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-7h2j-956f-4vf2** / CVE-2026-25547 — gravità ALTA (CVSS 8.7)
  - Problema: @isaacs/brace-expansion has Uncontrolled Resource Consumption
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 5.0.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7h2j-956f-4vf2) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-25547) · [Progetto](https://github.com/isaacs/brace-expansion/security/advisories/GHSA-7h2j-956f-4vf2)
  - Stato: risolto (2026-10-26) — dipendenza non più presente nei lockfile

### `@xmldom/xmldom` 0.8.11 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `@xmldom/xmldom` almeno a **0.8.15** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-27p8-2357-5qqv** / CVE-2026-83608 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: DocType `name` Injection Bypasses requireWellFormed
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 0.8.15
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-27p8-2357-5qqv) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83608) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-27p8-2357-5qqv)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-2v35-w6hq-6mfw** / CVE-2026-41673 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Uncontrolled recursion in XML serialization leads to DoS
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 0.8.13
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-2v35-w6hq-6mfw) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41673) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-2v35-w6hq-6mfw)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-4w3w-2rp5-g8jm** / CVE-2026-83605 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Attribute name injection via setAttribute() bypasses requireWellFormed
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 0.8.14
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-4w3w-2rp5-g8jm) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83605) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-4w3w-2rp5-g8jm)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-8344-3jmq-59r6** / CVE-2026-83613 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Quadratic-time attribute deduplication
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 0.8.15
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-8344-3jmq-59r6) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83613) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-8344-3jmq-59r6)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-93r5-fhx6-vmg9** / CVE-2026-83614 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Quadratic-time parsing via the malformed-input recovery path — `parseElementStartPart` re-scan and `normalize()` adjacent-text merge
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 0.8.15
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-93r5-fhx6-vmg9) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83614) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-93r5-fhx6-vmg9)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-965w-775f-mr7g** / CVE-2026-83615 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Quadratic-memory consumption
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 0.8.15
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-965w-775f-mr7g) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83615) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-965w-775f-mr7g)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-c7q8-3ch8-vqpv** / CVE-2026-83616 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Processing Instruction Target Injection Bypasses requireWellFormed
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 0.8.15
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-c7q8-3ch8-vqpv) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83616) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-c7q8-3ch8-vqpv)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-f6ww-3ggp-fr8h** / CVE-2026-41674 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom has XML injection through unvalidated DocumentType serialization
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 0.8.13
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-f6ww-3ggp-fr8h) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41674) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-f6ww-3ggp-fr8h)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-j759-j44w-7fr8** / CVE-2026-41672 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom has XML node injection through unvalidated comment serialization
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 0.8.13
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-j759-j44w-7fr8) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41672) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-j759-j44w-7fr8)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-w2rr-34g9-rvrj** / CVE-2026-83607 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: Element name injection via createElement() bypasses requireWellFormed
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 0.8.14
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-w2rr-34g9-rvrj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83607) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-w2rr-34g9-rvrj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-x4fp-j954-r2f4** / CVE-2026-83619 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom: End-tag Whitespace-Trim Regex ReDoS — quadratic backtracking in the 0.8.x end-tag parser
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 0.8.15
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-x4fp-j954-r2f4) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83619) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-x4fp-j954-r2f4)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-x6wf-f3px-wcqx** / CVE-2026-41675 — gravità ALTA (CVSS 8.7)
  - Problema: xmldom has XML node injection through unvalidated processing instruction serialization
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 0.8.13
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-x6wf-f3px-wcqx) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41675) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-x6wf-f3px-wcqx)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15
- **GHSA-wh4c-j3r5-mjhp** / CVE-2026-34601 — gravità ALTA (CVSS 7.5)
  - Problema: xmldom: XML injection via unsafe CDATA serialization allows attacker-controlled markup insertion
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 0.8.12
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-wh4c-j3r5-mjhp) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-34601) · [Progetto](https://github.com/xmldom/xmldom/security/advisories/GHSA-wh4c-j3r5-mjhp)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.8.15

### `joi` 18.0.2 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `joi` almeno a **18.2.6** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-6h2x-m376-mqjq** / CVE-2026-92599 — gravità ALTA (CVSS 8.7)
  - Problema: joi: Quadratic regular-expression backtracking in `Joi.string().isoDate()`
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 18.2.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-6h2x-m376-mqjq) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-92599) · [Progetto](https://github.com/hapijs/joi/security/advisories/GHSA-6h2x-m376-mqjq)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 18.3.0

### `minimatch` 10.1.1 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `minimatch` almeno a **10.2.3** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-3ppc-4f35-3m26** / CVE-2026-26996 — gravità ALTA (CVSS 8.7)
  - Problema: minimatch has a ReDoS via repeated wildcards with non-matching literal in pattern
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 10.2.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3ppc-4f35-3m26) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-26996) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-3ppc-4f35-3m26)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-23c5-xmqv-rm74** / CVE-2026-27904 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch ReDoS: nested *() extglobs generate catastrophically backtracking regular expressions
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 10.2.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-23c5-xmqv-rm74) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27904) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-23c5-xmqv-rm74)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-7r86-cg39-jmmj** / CVE-2026-27903 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch has ReDoS: matchOne() combinatorial backtracking via multiple non-adjacent GLOBSTAR segments
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 10.2.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7r86-cg39-jmmj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27903) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-7r86-cg39-jmmj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6

### `minimatch` 3.1.2 (dev)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `minimatch` almeno a **3.1.4** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-3ppc-4f35-3m26** / CVE-2026-26996 — gravità ALTA (CVSS 8.7)
  - Problema: minimatch has a ReDoS via repeated wildcards with non-matching literal in pattern
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 3.1.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3ppc-4f35-3m26) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-26996) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-3ppc-4f35-3m26)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-23c5-xmqv-rm74** / CVE-2026-27904 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch ReDoS: nested *() extglobs generate catastrophically backtracking regular expressions
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 3.1.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-23c5-xmqv-rm74) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27904) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-23c5-xmqv-rm74)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-7r86-cg39-jmmj** / CVE-2026-27903 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch has ReDoS: matchOne() combinatorial backtracking via multiple non-adjacent GLOBSTAR segments
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 3.1.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7r86-cg39-jmmj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27903) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-7r86-cg39-jmmj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6

### `minimatch` 5.1.6 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `minimatch` almeno a **5.1.8** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-3ppc-4f35-3m26** / CVE-2026-26996 — gravità ALTA (CVSS 8.7)
  - Problema: minimatch has a ReDoS via repeated wildcards with non-matching literal in pattern
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 5.1.7
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3ppc-4f35-3m26) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-26996) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-3ppc-4f35-3m26)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-23c5-xmqv-rm74** / CVE-2026-27904 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch ReDoS: nested *() extglobs generate catastrophically backtracking regular expressions
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 5.1.8
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-23c5-xmqv-rm74) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27904) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-23c5-xmqv-rm74)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-7r86-cg39-jmmj** / CVE-2026-27903 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch has ReDoS: matchOne() combinatorial backtracking via multiple non-adjacent GLOBSTAR segments
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 5.1.8
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7r86-cg39-jmmj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27903) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-7r86-cg39-jmmj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6

### `minimatch` 9.0.5 (dev)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `minimatch` almeno a **9.0.7** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-3ppc-4f35-3m26** / CVE-2026-26996 — gravità ALTA (CVSS 8.7)
  - Problema: minimatch has a ReDoS via repeated wildcards with non-matching literal in pattern
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 9.0.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3ppc-4f35-3m26) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-26996) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-3ppc-4f35-3m26)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-23c5-xmqv-rm74** / CVE-2026-27904 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch ReDoS: nested *() extglobs generate catastrophically backtracking regular expressions
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 9.0.7
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-23c5-xmqv-rm74) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27904) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-23c5-xmqv-rm74)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6
- **GHSA-7r86-cg39-jmmj** / CVE-2026-27903 — gravità ALTA (CVSS 7.5)
  - Problema: minimatch has ReDoS: matchOne() combinatorial backtracking via multiple non-adjacent GLOBSTAR segments
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 9.0.7
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7r86-cg39-jmmj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-27903) · [Progetto](https://github.com/isaacs/minimatch/security/advisories/GHSA-7r86-cg39-jmmj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.1.5, 5.1.9, 9.0.9, 10.2.6

### `source-map-js` 1.2.1 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `source-map-js` almeno a **1.2.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-68fv-2mgg-jv7q** / CVE-2026-93749 — gravità ALTA (CVSS 8.7)
  - Problema: source-map-js allows event-loop denial of service through indexed source-map section offsets
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.2.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-68fv-2mgg-jv7q) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93749)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.2.2

### `electron` 39.2.6 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `electron` almeno a **42.11.16** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-9qh4-3jw8-366w** / CVE-2026-102676 — gravità ALTA (CVSS 8.3)
  - Problema: Electron: <webview> can enable Node.js integration in Web Workers despite embedder restrictions
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 41.10.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-9qh4-3jw8-366w) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102676) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-9qh4-3jw8-366w)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-jfqg-hf23-qpw2** / CVE-2026-34780 — gravità ALTA (CVSS 8.3)
  - Problema: Electron: Context Isolation bypass via contextBridge VideoFrame transfer
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 39.8.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-jfqg-hf23-qpw2) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-34780) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-jfqg-hf23-qpw2)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-gr2m-v5gq-v685** / CVE-2026-102674 — gravità ALTA (CVSS 8.2)
  - Problema: Electron: Windows opened from a sandboxed top-level document do not inherit its sandbox restrictions
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 41.10.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-gr2m-v5gq-v685) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102674) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-gr2m-v5gq-v685)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-hq2x-r82h-9wj4** / CVE-2026-102673 — gravità ALTA (CVSS 8.2)
  - Problema: Electron drops inherited HTML sandbox restrictions for popups opened through OpenURLFromTab
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 41.10.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-hq2x-r82h-9wj4) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102673) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-hq2x-r82h-9wj4)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-532v-xpq5-8h95** / CVE-2026-34774 — gravità ALTA (CVSS 8.1)
  - Problema: Electron: Use-after-free in offscreen child window paint callback
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 39.8.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-532v-xpq5-8h95) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-34774) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-532v-xpq5-8h95)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-9wfr-w7mm-pc7f** / CVE-2026-34769 — gravità ALTA (CVSS 7.7)
  - Problema: Electron: Renderer command-line switch injection via undocumented commandLineSwitches webPreference
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 39.8.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-9wfr-w7mm-pc7f) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-34769) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-9wfr-w7mm-pc7f)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-8337-3p73-46f4** / CVE-2026-34771 — gravità ALTA (CVSS 7.5)
  - Problema: Electron: Use-after-free in WebContents fullscreen, pointer-lock, and keyboard-lock permission callbacks
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 39.8.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-8337-3p73-46f4) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-34771) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-8337-3p73-46f4)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-h7rp-cf8h-j98x** / CVE-2026-70601 — gravità ALTA (CVSS 7.5)
  - Problema: Electron: Context isolation bypass via Function.prototype.bind hijack
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 39.8.9
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-h7rp-cf8h-j98x) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70601) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-h7rp-cf8h-j98x)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-j84w-jfhq-vhvj** / CVE-2026-102675 — gravità ALTA (CVSS 7.4)
  - Problema: Electron: File and HTTP protocol handlers allow cross-origin reads without corsEnabled
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 41.10.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-j84w-jfhq-vhvj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102675) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-j84w-jfhq-vhvj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-jr5w-w6x2-84p9** / CVE-2026-115570 — gravità ALTA (CVSS 7.4)
  - Problema: Electron: Mitigation for compromised eMudhra intermediate certificates
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 42.11.16
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-jr5w-w6x2-84p9) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115570) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-jr5w-w6x2-84p9)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-v3j7-r9gq-3gjw** / CVE-2026-70604 — gravità ALTA (CVSS 7.4)
  - Problema: Electron: Custom protocol with supportFetchAPI but not corsEnabled allows cross-origin reads
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 39.8.10
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-v3j7-r9gq-3gjw) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70604) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-v3j7-r9gq-3gjw)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-9f4c-93c8-jc8g** / CVE-2026-70608 — gravità ALTA (CVSS 7.2)
  - Problema: Electron: Sandboxed iframe can bypass the allow-popups restriction via the OpenURL navigation path
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 39.8.10
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-9f4c-93c8-jc8g) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70608) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-9f4c-93c8-jc8g)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1
- **GHSA-jjp3-mq3x-295m** / CVE-2026-34770 — gravità ALTA (CVSS 7.0)
  - Problema: Electron: Use-after-free in PowerMonitor on Windows and macOS
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 39.8.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-jjp3-mq3x-295m) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-34770) · [Progetto](https://github.com/electron/electron/security/advisories/GHSA-jjp3-mq3x-295m)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 44.9.1

### `nanoid` 3.3.11 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `nanoid` almeno a **3.3.18** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-28wg-ghj8-5hjv** / CVE-2026-67214 — gravità ALTA (CVSS 8.2)
  - Problema: nanoid: non-secure generators can loop indefinitely with negative size
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 3.3.16
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-28wg-ghj8-5hjv) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-67214)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.3.20
- **GHSA-2v37-7h3g-55p8** / CVE-2026-67213 — gravità ALTA (CVSS 8.2)
  - Problema: nanoid: custom generators can loop indefinitely when size is zero
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 3.3.18
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-2v37-7h3g-55p8) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-67213)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.3.20
- **GHSA-xwg4-73v4-xw9w** / CVE-2026-73086 — gravità ALTA (CVSS 7.4)
  - Problema: nanoid: Integer Overflow or Wraparound
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 3.3.12
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-xwg4-73v4-xw9w) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73086) · [Progetto](https://github.com/ai/nanoid/security/advisories/GHSA-xwg4-73v4-xw9w)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 3.3.20

### `vite` 6.4.1 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `vite` almeno a **6.4.4** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-fx2h-pf6j-xcff** / CVE-2026-53571 — gravità ALTA (CVSS 8.2)
  - Problema: vite: `server.fs.deny` bypass on Windows alternate paths
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 6.4.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-fx2h-pf6j-xcff) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-53571) · [Progetto](https://github.com/vitejs/vite/security/advisories/GHSA-fx2h-pf6j-xcff)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 6.4.5
- **GHSA-p9ff-h696-f583** / CVE-2026-39363 — gravità ALTA (CVSS 8.2)
  - Problema: Vite Vulnerable to Arbitrary File Read via Vite Dev Server WebSocket
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 6.4.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-p9ff-h696-f583) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-39363) · [Progetto](https://github.com/vitejs/vite/security/advisories/GHSA-p9ff-h696-f583)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 6.4.5
- **GHSA-587h-7wmj-h5pm** / CVE-2026-112942 — gravità ALTA (CVSS 7.5)
  - Problema: launch-editor: `fs.existsSync()` existence check can be bypassed on Windows
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 6.4.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-587h-7wmj-h5pm) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-112942) · [Progetto](https://github.com/vitejs/launch-editor/security/advisories/GHSA-587h-7wmj-h5pm)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 6.4.5

### `lodash` 4.17.21 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `lodash` almeno a **4.18.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-r5fr-rjxr-66jc** / CVE-2026-4800 — gravità ALTA (CVSS 8.1)
  - Problema: lodash vulnerable to Code Injection via `_.template` imports key names
  - Impatto: Un attaccante potrebbe eseguire codice arbitrario sul server o sulla macchina che usa la libreria.
  - Versione corretta: 4.18.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-r5fr-rjxr-66jc) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-4800) · [Progetto](https://github.com/lodash/lodash/security/advisories/GHSA-r5fr-rjxr-66jc)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.18.1

### `app-builder-lib` 26.0.12 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `app-builder-lib` almeno a **26.15.0** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-7g7r-gx96-252g** / CVE-2026-54672 — gravità ALTA (CVSS 7.8)
  - Problema: electron-updater: Uncontrolled search path elements within `AppImage` built by `app-builder-lib`
  - Impatto: Vulnerabilità ad alto impatto; vedere le fonti per i dettagli.
  - Versione corretta: 26.15.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7g7r-gx96-252g) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-54672) · [Progetto](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-7g7r-gx96-252g)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 26.18.0

### `brace-expansion` 1.1.12 (dev)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `brace-expansion` almeno a **1.1.20** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-3jxr-9vmj-r5cp** / CVE-2026-13149 — gravità ALTA (CVSS 7.7)
  - Problema: brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.1.16
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3jxr-9vmj-r5cp) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13149) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-3jxr-9vmj-r5cp)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-6j4f-fj2g-mc7p** / CVE-2026-102276 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via uncontrolled recursion in parseCommaParts causing stack exhaustion
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.1.19
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-6j4f-fj2g-mc7p) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102276) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-6j4f-fj2g-mc7p)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-mh99-v99m-4gvg** / CVE-2026-14257 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via unbounded expansion length causing an out-of-memory process crash
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.1.17
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mh99-v99m-4gvg) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14257) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-mh99-v99m-4gvg)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-qhr7-859c-m2p7** / CVE-2026-102278 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via uncontrolled recursion on nested brace groups causing stack exhaustion
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 1.1.20
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-qhr7-859c-m2p7) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102278) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-qhr7-859c-m2p7)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-rgw5-rvv9-x895** / CVE-2026-69152 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 1.1.18
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-rgw5-rvv9-x895) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69152) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-rgw5-rvv9-x895)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12

### `brace-expansion` 2.0.2 (dev)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `brace-expansion` almeno a **2.1.6** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-3jxr-9vmj-r5cp** / CVE-2026-13149 — gravità ALTA (CVSS 7.7)
  - Problema: brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3jxr-9vmj-r5cp) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13149) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-3jxr-9vmj-r5cp)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-6j4f-fj2g-mc7p** / CVE-2026-102276 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via uncontrolled recursion in parseCommaParts causing stack exhaustion
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.5
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-6j4f-fj2g-mc7p) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102276) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-6j4f-fj2g-mc7p)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-mh99-v99m-4gvg** / CVE-2026-14257 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via unbounded expansion length causing an out-of-memory process crash
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.3
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mh99-v99m-4gvg) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14257) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-mh99-v99m-4gvg)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-qhr7-859c-m2p7** / CVE-2026-102278 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via uncontrolled recursion on nested brace groups causing stack exhaustion
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.1.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-qhr7-859c-m2p7) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102278) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-qhr7-859c-m2p7)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12
- **GHSA-rgw5-rvv9-x895** / CVE-2026-69152 — gravità ALTA (CVSS 7.5)
  - Problema: brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation
  - Impatto: Bypass di controlli di sicurezza o esposizione di dati/credenziali.
  - Versione corretta: 2.1.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-rgw5-rvv9-x895) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69152) · [Progetto](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-rgw5-rvv9-x895)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 1.1.21, 2.1.7, 5.0.12

### `ip-address` 10.1.0 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `ip-address` almeno a **10.3.1** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-mwp4-54f8-5fhr** / CVE-2026-69192 — gravità ALTA (CVSS 7.7)
  - Problema: ip-address: Address4 decodes leading-zero octets as decimal while resolvers decode them as octal, allowing SSRF and trust-boundary bypass
  - Impatto: Il server può essere indotto a fare richieste verso indirizzi interni o arbitrari (SSRF).
  - Versione corretta: 10.3.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mwp4-54f8-5fhr) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69192) · [Progetto](https://github.com/beaugunderson/ip-address/security/advisories/GHSA-mwp4-54f8-5fhr)
  - Stato: risolto (2026-10-26) — dipendenza non più presente nei lockfile

### `tmp` 0.2.5 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `tmp` almeno a **0.2.6** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-ph9p-34f9-6g65** / CVE-2026-44705 — gravità ALTA (CVSS 7.7)
  - Problema: tmp has Path Traversal via unsanitized prefix/postfix that enables directory escape
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 0.2.6
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-ph9p-34f9-6g65) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44705) · [Progetto](https://github.com/raszi/node-tmp/security/advisories/GHSA-ph9p-34f9-6g65)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 0.2.7

### `browserslist` 4.28.1 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `browserslist` almeno a **4.28.7** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-73wf-gq98-2v4g** / CVE-2026-73088 — gravità ALTA (CVSS 7.5)
  - Problema: Browserslist: Uncaught crash / prototype write via untrusted browserslist-stats.json custom stats (normalizeStats)
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 4.28.7
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-73wf-gq98-2v4g) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73088) · [Progetto](https://github.com/browserslist/browserslist/security/advisories/GHSA-73wf-gq98-2v4g)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.29.4
- **GHSA-c83g-rgw3-j3cx** / CVE-2026-73089 — gravità ALTA (CVSS 7.5)
  - Problema: Browserslist: Unbounded memory growth (no cache eviction) via distinct query results, leading to eventual OOM
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 4.28.7
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-c83g-rgw3-j3cx) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73089) · [Progetto](https://github.com/browserslist/browserslist/security/advisories/GHSA-c83g-rgw3-j3cx)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 4.29.4

### `picomatch` 2.3.1 (dev)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `picomatch` almeno a **2.3.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-c2c7-rcm5-vvqj** / CVE-2026-33671 — gravità ALTA (CVSS 7.5)
  - Problema: Picomatch has a ReDoS vulnerability via extglob quantifiers
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 2.3.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-c2c7-rcm5-vvqj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33671) · [Progetto](https://github.com/micromatch/picomatch/security/advisories/GHSA-c2c7-rcm5-vvqj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.3.2, 4.0.7

### `picomatch` 4.0.3 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `picomatch` almeno a **4.0.4** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-c2c7-rcm5-vvqj** / CVE-2026-33671 — gravità ALTA (CVSS 7.5)
  - Problema: Picomatch has a ReDoS vulnerability via extglob quantifiers
  - Impatto: Denial of Service: input appositamente costruito può bloccare o rallentare fortemente il processo.
  - Versione corretta: 4.0.4
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-c2c7-rcm5-vvqj) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33671) · [Progetto](https://github.com/micromatch/picomatch/security/advisories/GHSA-c2c7-rcm5-vvqj)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 2.3.2, 4.0.7

### `postcss` 8.5.6 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `postcss` almeno a **8.5.18** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-6g55-p6wh-862q** / CVE-2026-45623 — gravità ALTA (CVSS 7.5)
  - Problema: PostCSS: Arbitrary file read and information disclosure via attacker-controlled sourceMappingURL in CSS comments
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 8.5.12
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-6g55-p6wh-862q) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45623) · [Progetto](https://github.com/postcss/postcss/security/advisories/GHSA-6g55-p6wh-862q)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 8.5.31
- **GHSA-r28c-9q8g-f849** / CVE-2026-73646 — gravità ALTA (CVSS 7.5)
  - Problema: PostCSS: Path Traversal in Previous Source Map Auto-Loading (sourceMappingURL) leads to Arbitrary .map File Disclosure
  - Impatto: Possibile lettura/scrittura di file fuori dalle cartelle previste.
  - Versione corretta: 8.5.18
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-r28c-9q8g-f849) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73646) · [Progetto](https://github.com/postcss/postcss/security/advisories/GHSA-r28c-9q8g-f849)
  - Stato: risolto (2026-10-26) — versione ora nel lockfile: 8.5.31

### `follow-redirects` 1.16.1 (prod)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `follow-redirects` almeno a **1.16.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-mrwp-f3q8-3g9p** / CVE-2026-116689 — gravità ALTA (CVSS 8.2 v4.0; 5.9 v3.1)
  - Problema: follow-redirects: Cross-realm sensitiveHeaders arrays are discarded and credential headers leak on cross-origin redirects
  - Impatto: Esposizione di credenziali: se l'opzione `sensitiveHeaders` viene passata come array creato in un altro contesto JavaScript (es. `vm`, iframe, worker), viene ignorata e intestazioni sensibili possono essere inoltrate a un dominio diverso durante un redirect.
  - Versione corretta: 1.16.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mrwp-f3q8-3g9p) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-116689) · [Progetto](https://github.com/follow-redirects/follow-redirects/security/advisories/GHSA-mrwp-f3q8-3g9p)
  - Rilevata il: 2026-10-31
  - Stato: aperto

### `joi` 18.3.0 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `joi` almeno a **18.3.1** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test. Il rischio pratico è più basso perché il pacchetto è usato solo in sviluppo/build.

- **GHSA-4528-x5fx-h6hg** / CVE-2026-118772 — gravità ALTA (CVSS 7.5)
  - Problema: joi: quadratic-time split in `string().email({ multiple: true })` allows denial of service
  - Impatto: Denial of Service: con la regola `Joi.string().email({ multiple: true })` un input con lunghe sequenze di spazi richiede tempo quadratico e può bloccare il processo Node.js.
  - Versione corretta: 18.3.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-4528-x5fx-h6hg) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118772) · [Progetto](https://github.com/hapijs/joi/security/advisories/GHSA-4528-x5fx-h6hg)
  - Rilevata il: 2026-10-31
  - Stato: aperto

### `cross-spawn` 7.0.6 (dev)

File: `client/package-lock.json`, `package-lock.json`

**Azione consigliata:** aggiornare `cross-spawn` almeno a **7.1.1** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test.

- **GHSA-ghv9-86vm-4v8m** / CVE-2026-137199 — gravità CRITICA (CVSS 9.2)
  - Problema: cross-spawn: Command injection on Windows when spawning batch files
  - Impatto: solo su Windows: quando tramite `cross-spawn` si avvia un file batch (`.bat`/`.cmd`, ad esempio `npm.cmd`) che inoltra gli argomenti, un argomento non fidato costruito ad arte può uscire dalle virgolette ed eseguire comandi arbitrari. Su Linux e macOS (server, container, CI Linux) non si applica; rilevante solo per chi sviluppa o compila su Windows passando input non fidati.
  - Versione corretta: 7.1.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137199) · [Progetto](https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-ghv9-86vm-4v8m)
  - Rilevata il: 2026-12-01
  - Stato: aperto

- **GHSA-m6qr-m48x-3xhh** / CVE-2026-137198 — gravità ALTA (CVSS 8.3)
  - Problema: cross-spawn: Argument injection on Windows via backslashes before a double quote
  - Impatto: Solo su Windows: quando un comando viene eseguito tramite `cmd.exe`, argomenti non fidati con barre rovesciate prima di un doppio apice possono chiudere l'apice e iniettare argomenti aggiuntivi nel comando. Non rilevante su Linux/macOS né se gli argomenti passati non provengono da input esterno.
  - Versione corretta: 7.1.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137198)
  - Rilevata il: 2026-12-04
  - Stato: aperto

- **GHSA-w3gc-668g-rf8f** / CVE-2026-137197 — gravità ALTA (CVSS 8.1)
  - Problema: cross-spawn: Command injection on Windows when the command is not a plain program name or path
  - Impatto: Solo su Windows: se il comando eseguito tramite `cmd.exe` non è un semplice nome di programma o percorso (contiene apici, delimitatori, spazi finali ecc.), argomenti non fidati possono portare all'iniezione di comandi arbitrari. Non rilevante su Linux/macOS né se gli argomenti passati non provengono da input esterno.
  - Versione corretta: 7.1.1
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-w3gc-668g-rf8f) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137197)
  - Rilevata il: 2026-12-06
  - Stato: aperto


### `tar` 7.5.22 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `tar` almeno a **8.0.2** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test. Il rischio pratico è più basso perché il pacchetto è usato solo in sviluppo/build.

- **GHSA-25mm-r35j-6hgm** / CVE-2026-140252 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar UnpackSync never completes sync-stream extraction after any failing entry
  - Impatto: Denial of Service: un archivio tar costruito ad arte può bloccare l'estrazione, mandare in crash il processo o esaurire memoria/CPU. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-25mm-r35j-6hgm) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140252)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-3wwj-8j6r-q339** / CVE-2026-140250 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Symlink containment bypass via chained symlinks
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-3wwj-8j6r-q339) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140250)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-4pf9-5fpx-xmr6** / CVE-2026-140249 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Symlink target escapes the extraction directory through an in-archive symlink chain
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-4pf9-5fpx-xmr6) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140249)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-6wwr-g865-f46r** / CVE-2026-140248 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Nested symlink target can escape node-tar extraction root
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-6wwr-g865-f46r) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140248)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-72fp-85cc-g945** / CVE-2026-140241 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar crashes the process with an uncaught exception on a 4-byte zstd magic header
  - Impatto: Denial of Service: un archivio tar costruito ad arte può bloccare l'estrazione, mandare in crash il processo o esaurire memoria/CPU. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-72fp-85cc-g945) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140241)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-7c32-79xj-j3jp** / CVE-2026-140240 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar: A small archive exhausts memory or CPU through path-reservation bookkeeping
  - Impatto: Denial of Service: un archivio tar costruito ad arte può bloccare l'estrazione, mandare in crash il processo o esaurire memoria/CPU. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.2
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-7c32-79xj-j3jp) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140240)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-98v3-7xjr-fg83** / CVE-2026-140251 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar async extraction deadlocks permanently when an entry's linkpath is a hierarchical ancestor/descendant
  - Impatto: Denial of Service: un archivio tar costruito ad arte può bloccare l'estrazione, mandare in crash il processo o esaurire memoria/CPU. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-98v3-7xjr-fg83) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140251)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-ffhw-4r4q-5cwv** / CVE-2026-140239 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Global PAX extended header injects attacker-controlled linkpath into tar.Parser
  - Impatto: un archivio tar costruito ad arte può falsificare nome, percorso, dimensione o altri attributi delle voci (header PAX/GNU), con possibili file scritti in posizioni non previste o differenze rispetto a quanto vedono altri strumenti di controllo. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-ffhw-4r4q-5cwv) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140239)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-gvrf-jx37-rjv5** / CVE-2026-140247 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Symlink linkpath escape check is lexical ('..' after an in-archive symlink)
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-gvrf-jx37-rjv5) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140247)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-hqgx-p3r3-2cfg** / CVE-2026-140246 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: SymbolicLink extraction escapes the extraction directory on non-Windows hosts via backslashes
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-hqgx-p3r3-2cfg) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140246)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-jmj2-9c5q-vw73** / CVE-2026-140245 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Symlink linkpath containment bypass via entry paths ending in '/.'
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-jmj2-9c5q-vw73) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140245)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-mhqm-9wj8-w7r4** / CVE-2026-140244 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Symlink containment bypass via nested symlink + '..' (lexical linkpath check)
  - Impatto: estraendo un archivio tar non fidato, un link simbolico costruito ad arte può puntare fuori dalla cartella di estrazione: se l'applicazione poi legge, copia o scrive i file estratti può accedere a file esterni a quella cartella. Rilevante solo se si estraggono archivi provenienti da fonti non fidate.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mhqm-9wj8-w7r4) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140244)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-mpg7-vg3p-wc3m** / CVE-2026-140238 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Newline injection in PAX extended-header records enables entry-attribute forgery
  - Impatto: un archivio tar costruito ad arte può falsificare nome, percorso, dimensione o altri attributi delle voci (header PAX/GNU), con possibili file scritti in posizioni non previste o differenze rispetto a quanto vedono altri strumenti di controllo. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-mpg7-vg3p-wc3m) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140238)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-ph3c-p786-j4rp** / CVE-2026-140242 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar: Non-finite PAX size (Infinity) bypasses validation, causing extraction entry loss
  - Impatto: Denial of Service: un archivio tar costruito ad arte può bloccare l'estrazione, mandare in crash il processo o esaurire memoria/CPU. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 7.5.24
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-ph3c-p786-j4rp) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140242)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-qv2w-fc3h-pm27** / CVE-2026-140236 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar: Archive framing differential from PAX size still being applied to GNU/PAX meta entries
  - Impatto: un archivio tar costruito ad arte può falsificare nome, percorso, dimensione o altri attributi delle voci (header PAX/GNU), con possibili file scritti in posizioni non previste o differenze rispetto a quanto vedono altri strumenti di controllo. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-qv2w-fc3h-pm27) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140236)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-rgjp-p5j7-w36x** / CVE-2026-140235 — gravità ALTA (CVSS 7.2)
  - Problema: node-tar parses PAX extended headers by newline-splitting instead of length-delimiting
  - Impatto: un archivio tar costruito ad arte può falsificare nome, percorso, dimensione o altri attributi delle voci (header PAX/GNU), con possibili file scritti in posizioni non previste o differenze rispetto a quanto vedono altri strumenti di controllo. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-rgjp-p5j7-w36x) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140235)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-wpwg-r92p-fjjh** / CVE-2026-140234 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar: Incomplete NUL-byte truncation in ustar, GNU, and PAX names causes name differentials
  - Impatto: un archivio tar costruito ad arte può falsificare nome, percorso, dimensione o altri attributi delle voci (header PAX/GNU), con possibili file scritti in posizioni non previste o differenze rispetto a quanto vedono altri strumenti di controllo. Rilevante solo se si elaborano archivi non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-wpwg-r92p-fjjh) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140234)
  - Rilevata il: 2026-12-02
  - Stato: aperto

- **GHSA-9hmx-4f52-v64x** / CVE-2026-140231 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar: Decompression within the ratio limit is buffered in memory without backpressure, and zero-size entries queue without bound
  - Impatto: Denial of Service: un archivio tar costruito ad arte può far consumare memoria in modo incontrollato (OOM) e terminare il processo. Rilevante solo se si elaborano archivi tar non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-9hmx-4f52-v64x) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140231)
  - Rilevata il: 2026-12-03
  - Stato: aperto

- **GHSA-xm6h-2993-3ch9** / CVE-2026-140230 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar PathReservations.getDirs() quadratic memory amplification via unbounded symlink linkpath depth — uncatchable OOM process kill
  - Impatto: Denial of Service: un archivio tar costruito ad arte può far consumare memoria in modo incontrollato (OOM) e terminare il processo. Rilevante solo se si elaborano archivi tar non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-xm6h-2993-3ch9) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140230)
  - Rilevata il: 2026-12-03
  - Stato: aperto

- **GHSA-9239-v992-p74f** / CVE-2026-140229 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar: Denial of service via unbounded memory allocation bypassing maxDecompressionRatio
  - Impatto: Denial of Service: un archivio tar compresso costruito ad arte (anche di poche decine di KB) può far allocare memoria in modo incontrollato prima che scatti il limite `maxDecompressionRatio`, terminando il processo. Rilevante solo se si elaborano archivi tar non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-9239-v992-p74f) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140229)
  - Rilevata il: 2026-12-06
  - Stato: aperto

- **GHSA-343g-5v7x-x325** / CVE-2026-140118 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar: Uncapped linkpath drives quadratic getDirs in async path reservation causing uncatchable OOM DoS
  - Impatto: Denial of Service: un archivio tar costruito ad arte può far consumare memoria in modo incontrollato (OOM) e terminare il processo. Rilevante solo se si elaborano archivi tar non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-343g-5v7x-x325) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140118)
  - Rilevata il: 2026-12-08
  - Stato: aperto

- **GHSA-5qxq-cgm8-6j7r** / CVE-2026-140119 — gravità ALTA (CVSS 7.1)
  - Problema: node-tar async extract: deep symlink linkpath reaches quadratic getDirs, causing uncatchable heap-exhaustion DoS
  - Impatto: Denial of Service: un archivio tar costruito ad arte può far consumare memoria in modo incontrollato (OOM) e terminare il processo. Rilevante solo se si elaborano archivi tar non fidati.
  - Versione corretta: 8.0.0
  - Fonti verificate: [GHSA](https://github.com/advisories/GHSA-5qxq-cgm8-6j7r) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140119)
  - Rilevata il: 2026-12-08
  - Stato: aperto

### `axios` 1.20.0 (prod)

File: `client/package-lock.json`, `package-lock.json (dev)`
Data rilevazione: 2026-12-24

**Azione consigliata:** aggiornare `axios` almeno alla versione **1.21.0** (o forzarla via `overrides` se dipendenza transitiva), rigenerare il lockfile e rieseguire build e test.

**Stato:** aperto

- **GHSA-6746-99mh-37fc / CVE-2026-139876** — Gravità: ALTA (CVSS 4.0: 8.2; CVSS 3.1 su NVD: 5.9) — Versione corretta: **1.21.0**
  - Impatto: Se un attaccante riesce a inquinare `Object.prototype.unsubscribe` (prototype pollution), l'adattatore fetch di `axios` solleva un'eccezione non gestita durante la pulizia di `AbortSignal`, causando il crash del processo Node.js (Denial of Service).
  - Fonti: [GitHub Advisory](https://github.com/advisories/GHSA-6746-99mh-37fc) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139876)

### `js-yaml` 4.3.2 (dev)

File: `client/package-lock.json`

**Azione consigliata:** aggiornare `js-yaml` almeno a **4.3.3** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o forzare la versione tramite le sostituzioni del gestore di pacchetti), rigenerare il lockfile e rieseguire build e test. Il rischio pratico è più basso perché il pacchetto è usato solo in sviluppo/build.

- **GHSA-2xrw-5p2q-h55j** / CVE-2026-162278 — gravità ALTA (CVSS 7.5)
  - Pacchetto e versione installata: `js-yaml` 4.3.2
  - Problema: js-yaml: Uncontrolled Resource Consumption
  - Impatto: Un documento YAML non attendibile con alias ripetuti nelle chiavi può consumare enormi quantità di CPU e memoria e arrestare il processo.
  - Versione corretta: 4.3.3
  - Fonti verificate: [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162278) · [Progetto](https://github.com/nodeca/js-yaml/security/advisories/GHSA-2xrw-5p2q-h55j)
  - Rilevata il: 2026-12-30
  - Stato: aperto

### `js-yaml` 4.3.2 (prod)

File: `package-lock.json`

**Azione consigliata:** aggiornare `js-yaml` almeno a **4.3.3** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o forzare la versione tramite le sostituzioni del gestore di pacchetti), rigenerare il lockfile e rieseguire build e test.

- **GHSA-2xrw-5p2q-h55j** / CVE-2026-162278 — gravità ALTA (CVSS 7.5)
  - Pacchetto e versione installata: `js-yaml` 4.3.2
  - Problema: js-yaml: Uncontrolled Resource Consumption
  - Impatto: Un documento YAML non attendibile con alias ripetuti nelle chiavi può consumare enormi quantità di CPU e memoria e arrestare il processo.
  - Versione corretta: 4.3.3
  - Fonti verificate: [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162278) · [Progetto](https://github.com/nodeca/js-yaml/security/advisories/GHSA-2xrw-5p2q-h55j)
  - Rilevata il: 2026-12-30
  - Stato: aperto
