---
title: Komponentenreferenz
description: Attestree Schlüsselkomponenten — Ingest-Evidenz, Attestierung, eingezäunter Feed, Groups × Rings, Update-Pipeline, CVE-Index und die Community Edition mit ihrer Lizenzgrenze
---

## Ingest-Evidenz

Das Ingest Gate vertraut nicht darauf, was ein Paket *behauptet*; es hält fest, was der Installer *tut*. Jede Aufnahmeentscheidung stützt sich auf Evidenz, die gesammelt wird, bevor ein Endpunkt das Artefakt sieht.

| Evidenz | Was sie belegt |
|---------|----------------|
| **Installer-Signatur** | Die Authenticode-Signatur des Installers wird geprüft; ein unsignierter Installer oder ein gewechselter Signer stoppt die unbeaufsichtigte Pipeline. Vom Hersteller signierte Chocolatey- und Scoop-Versionen gelten als attested-signed |
| **Publisher-Kontinuität** | Ein geändertes Signaturzertifikat desselben Publishers wird sichtbar gemacht, nicht still akzeptiert |
| **Sandbox-Detonation** | Die Version wird in einer kurzlebigen VM tatsächlich installiert, standardmässig offline; Chocolatey und Scoop mit der Installation des jeweiligen Managers |
| **Beobachtete SBOM** | Eine CycloneDX-SBOM aus der beobachteten Installation (Syft), nicht aus den Angaben des Publishers |
| **Promotion-Gate** | Ein Gate auf der Attestierungsstufe ist standardmässig aus; eingeschaltet verlangt es eine getippte Bestätigung, bevor eine Version unter attested-signed einen Ring erreicht |

Die Aufnahme-/Ablehnungsentscheidung ist reproduzierbar und überprüfbar: Jedes Verdikt verweist auf die Evidenz, auf der es beruht.

---

## Attestierung & Evidenz-Bundles

Die Aufnahme ist kein Nebeneffekt; sie erzeugt Evidenz.

- **Signiertes in-toto-Statement**: Jede attestierte Version erhält ein in-toto Statement v1 in einem DSSE-Umschlag, signiert mit ECDSA P-256 durch den eigenen Schlüssel des Deployments und zusammen mit ihren SBOMs abgelegt. Es hält fest, was das Deployment beobachtet hat; SLSA-Build-Provenance ist es nicht, weil Attestree den Installer des Herstellers nicht baut.
- **Nativ, nicht umhüllt**: Signierung, SBOM-Erzeugung und Richtlinie sind eingebaut. Es braucht keinen externen cosign-Wrapper, kein separates SBOM-Tool und keinen Admission Controller.
- **Unabhängig verifizierbar**: Ein Auditor verifiziert ein Receipt mit einem CLI-Aufruf oder einem kurzen Skript, ohne der ausrollenden Partei vertrauen zu müssen.
- **Export von Evidenz-Bundles**: Die gesamte Evidenz lässt sich als signiertes Bundle exportieren und offline verifizieren. Der Export funktioniert in der freien Edition; hardwaregestützte Schlüsselverwahrung (HSM / vTPM-gebundene Roots) steht auf der kommerziellen Roadmap.

Das schliesst die Lücke, die der Status quo offenlässt: Wenn ein Artefakt ausgeliefert wird, „weil das CDN es sagte", kann Monate später niemand die Frage des Auditors beantworten. Mit Attestree ist die Antwort ein signierter Datensatz.

---

## Eingezäunter winget-Feed

- **Eigene Quelle**: eine spezifikationskonforme winget-REST-Quelle, die nur aufgenommene Pakete ausliefert.
- **Eingezäunte Endpunkte**: Der Agent bindet Endpunkte an diese Quelle; ein normales `winget install` löst gegen den freigegebenen Katalog auf, nicht gegen das öffentliche Repository.
- **Hash-gepinnt**: Endpunkte installieren nur exakt den freigegebenen SHA-256.
- **Chocolatey und Scoop**: kommen nur als Bytes vom Server und nur auf Endpunkte, deren Groups die App nennen.
- **Eigene Apps**: Ein beanspruchtes Paket-ID-Präfix wird nur aus seiner privaten Quelle gelesen, nie aus dem öffentlichen Katalog. Quellen und CI-Pipelines (GitHub, GitHub Enterprise Server, Azure DevOps) werden in der Konsole verwaltet; Installer kommen per Upload oder aus einer Pipeline mit eigenem OIDC-Token und werden wie jede andere Version attestiert. Endpunkte ab Agent 0.252.0 installieren sie: einer, der auf die eigene Quelle des Operators gesperrt ist, aus dem attestierten Feed, einer ohne Sperre aus einer Eigene-Apps-Quelle neben der öffentlichen.

---

## Groups × Rings

Groups bestimmen *was*; Rings bestimmen *welche Version*.

| Ring | Rolle |
|------|-------|
| **Canary** | Erste, kleinste Exposition; erkennt Defekte früh |
| **Pilot** | Breitere Validierungskohorte |
| **Broad** | Mehrheit der Flotte |
| **All** | Vollständiger Rollout |

- **PC-Groups**: versionsfreie Sets von Paketen, die winget, Chocolatey und Scoop mischen können; ein Endpunkt konvergiert zur Vereinigung seiner Groups.
- **Bulk-Promotion**: Operatoren prüfen freigegebene Artefakte und befördern sie in einer Aktion in einen Ring. Jede Promotion ist ein signiertes Ereignis.
- **Rollback in einem Schritt**: Jeder Ring hält einen gesicherten Vorgänger, und ein Rollback macht ihn wieder zur Version des Rings.
- **Wartungsfenster und Freezes**: ein Standardfenster pro Tenant, Fenster pro Group und pro Paket sowie datierte Freezes bestimmen, wann Endpunkte installieren; ein Critical- oder KEV-Fix kommt standardmässig innert drei Tagen trotzdem durch.
- **Bestätigungspflichtige Rollback-Vorschläge**: Rollback-Vorschläge für CVE-, Slow-Burn- und Installationsfehler-Signale sind standardmässig aus; der Operator bestätigt jeden einzeln, und auf einer Standardinstallation lässt sich das Bestätigen noch nicht einschalten.

---

## Unbeaufsichtigte Update-Pipeline

Eine optionale Pipeline hält winget-Pakete und abonnierte Chocolatey- und Scoop-Apps aktuell, ohne das Gate aufzugeben:

- Neue Upstream-Versionen werden aufgenommen, detoniert und Ring für Ring befördert.
- Die Pipeline **stoppt in einer Review-Queue**, wenn sich das Signaturzertifikat eines Publishers ändert oder ein Installer unsigniert eintrifft.
- Der Endpoint-Agent aktualisiert sich selbst über dieselben Rings, mit Pause, Resume, Abort und lokalem Rollback-Floor.

---

## Flotteninventar & CVE-Index

- **Beobachtetes Inventar**: winget, Chocolatey und Scoop werden inventarisiert und deployt; Software, die ausserhalb eines Paketmanagers ankam, erscheint über die Uninstall-Einträge des Endpunkts.
- **Selbst gehosteter CVE-Index**: Das beobachtete Inventar wird mit der öffentlichen CVE-Liste (cvelistV5) und dem CISA-KEV-Katalog abgeglichen; die Daten werden ausschliesslich heruntergeladen.
- **Air-Gap-tauglich**: Ein Offline-Index-Bundle versorgt Hosts ohne ausgehenden Zugriff.
- **CVE-Reaktion**: Eine Karte pro Produkt führt zu «Deploy fix», das die korrigierte Version pro getippter Bestätigung um einen Ring befördert.

---

## Community Edition und Lizenzgrenze

Die Plattform ist Closed-Source, die kostenlose Community Edition eingeschlossen. Zwei Teile sind Open Source unter Apache-2.0, mit einer bewussten Lizenzgrenze zwischen ihnen und der Plattform.

| Komponente | Lizenz / Distribution |
|------------|-----------------------|
| **Installer-Shim + IPC-Vertrag** | Apache-2.0 (Open Source) |
| **Publish-Tools** ([attestree/publish](https://github.com/attestree/publish)) | Apache-2.0 (Open Source) |
| **Plattform-Control-Plane** | Closed-Source, kommerziell |
| **Community Edition** | Kostenloser, selbst gehosteter Docker-Compose-Stack ohne Cloud-Abhängigkeit; Closed-Source (EULA); Sigstore-cosign-signierte Images; Early Access |
| **Kommerzielle Topologie** | Eine dedizierte Instanz im eigenen Azure-Abonnement des Kunden, bereitgestellt, aktualisiert und betrieben durch Attestree, im externen oder internen Netzmodus; kein geteiltes Multi-Tenant-SaaS |

Die Lizenzgrenze wird mechanisch im Build durchgesetzt, sodass Closed-Source-Code nicht versehentlich umlizenziert werden kann. Ein `git mv` eines Projekts zwischen dem offenen und dem geschlossenen Baum lässt den Build fehlschlagen, statt seine Lizenz still zu ändern.

Die Community Edition läuft auf dem eigenen Server des Kunden, damit steht kein Anbieter zwischen ihm und seiner Flotte. Sie ist für den Betrieb gebaut, nicht nur für die Demo:

- **Konten**: vier richtliniengestützte Rollen, TOTP-Zwei-Faktor und ein Break-Glass-Recovery-CLI. SSO ist in jeder kommerziellen Stufe enthalten und kein Upsell.
- **Enrollment**: Setup-Token beim ersten Start und Enrollment-Tokens, die aus der URL erzeugt werden, die Agents tatsächlich verwenden.
- **Runbooks**: Backup/Restore, Downgrade/Rollback mit Rollback-Ledger und ein Caddy-TLS-Overlay für ein vertrauenswürdiges HTTPS-Frontend.

---

## Marketing-Website

Die öffentliche Website unter attestree.com präsentiert Produktseiten, Käufersegmente, Compliance-Zuordnungen (etwa NIS2), eine Produktseite pro Paketmanager, eine Trust-Seite, die jedes Versprechen mit seinem Referenzdokument verlinkt, Vergleiche, veröffentlichte Spezifikationen für jedes signierte Prädikat, Research-Essays, praktische Anleitungen, etwa zum Einzäunen einer Flotte auf eine private winget-Quelle, einen öffentlichen Changelog, eine anklickbare, nur lesende Demo der Konsole und eine Warteliste.

- **Statischer Astro-Build** mit Tailwind + MDX, deployt auf Cloudflare Pages (Preview-Deploy pro PR), mit zur Build-Zeit generierten OG-Bildern, Structured Data und `llms.txt`.
- **Warteliste** läuft als Same-Origin Cloudflare Pages Function mit D1 in einer EU-Jurisdiktion, mit gehärteter Turnstile-Verifikation und dokumentierter Datenverarbeitung.
- **Source-of-Truth-Disziplin**: Die Website-Texte werden bei jedem Plattform-Release neu abgeglichen, mit einer expliziten Trennung zwischen ausgeliefert und Roadmap. Aussagen, die das Produkt noch nicht belegt, etwa WDAC-Durchsetzung, werden entfernt statt relativiert.
- **Build-Security-Baseline**: SHA-gepinnte Actions, least-privilege Token, committetes Lockfile, Dependabot, ein `npm audit` CI-Gate und `security.txt`.

---

## Rolle

Architektur und Umsetzung end-to-end: das Ingest-Evidenz- und Attestierungsmodell, der eingezäunte Feed, der Groups-×-Rings-Deployment-Lebenszyklus, die unbeaufsichtigte Update-Pipeline, Flotteninventar und CVE-Index, die Strategie zur Lizenz-Segregation sowie die öffentliche Marketing-Website und die Community-Edition-Distribution. Die Plattform ist auf ein Compliance-taugliches Niveau ausgelegt, damit die Architektur offen bleibt für grössere regulierte Deployments, wenn der Umfang wächst.
