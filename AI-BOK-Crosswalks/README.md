# AI-BOK crosswalks (v1.6, november 2026)

Machineleesbare koppelingen tussen AI-BOK (urn:aibok:...) en andere kaders. AI-BOK-inhoud: CC BY 4.0, naamsvermelding Jan Willem van Veen, AI-BOK. Kaders van derden alleen met naam, versie en identificatie. Rijen met status te_verifieren zijn nog niet tegen de primaire bron bevestigd; de koppelingen zelf zijn een voorstel van de samensteller.

## Deel A: faalmodi, certificeringen, Algoritmekader

Deze map bevat open crosswalk-bestanden die AI-BOK-identifiers (urn:aibok:KA1..KA13, urn:aibok:FM01..FM27) koppelen aan externe taxonomieën. Deel a omvat drie bestanden:

| Bestand | Backlog | Rijen | te_verifieren |
|---|---|---|---|
| `fm-mit-crosswalk.csv` | B-098 | 27 (FM01-FM27) | 0 |
| `kg-certificeringen.csv` | B-102 | 48 | 8 (alle ITIL-rijen) |
| `algoritmekader-brug.csv` | B-101 | 170 (62 vereisten, 108 maatregelen) | 0 |

Opgesteld op 2026-11-24.

## Bronnen (geraadpleegd 2026-11-24)

**MIT AI Risk Repository, Domain Taxonomy.** https://airisk.mit.edu/risks. 7 domeinen en 24 subdomeinen. De meest recente repositoryversie die de site noemt is Version 4 (4 december 2025, https://airisk.mit.edu/blog/repository-update-december-2025). Die update voegde frameworks en risicocategorieën toe en meldt geen wijziging van de domeinstructuur. Op de site staat geen aparte versie of datum voor de Domain Taxonomy. Methode: Slattery et al., arXiv:2408.12622. De data van de repository staan onder CC BY 4.0.

**AI Incident Database (AIID).** https://incidentdatabase.ai. Alleen incidenten waarvan de /cite/-pagina is geopend: 4, 6, 65, 159, 352, 528, 639, 1152, 1158, 1804 (541 en 473 staan alleen als alternatief in de notitie). AIID 159 is door AIID zelf afgewaardeerd tot "issue". Dat staat in de notitie.

**OECD AI Incidents Monitor (AIM).** https://oecd.ai/en/incidents. Geopende records: 2024-08-19-ef40, 2024-08-27-975d, 2026-03-30-23f5, 2026-04-05-2282, 2026-07-23-7025, 2026-11-07-2c3e. Ook geopend, maar alleen in een notitie genoemd: 2025-07-23-581e, 2026-08-18-da47, 2026-09-18-b6de. Let op: de samenvattingen in AIM zijn deels automatisch gegenereerd uit nieuwsberichten.

**IAPP AIGP Body of Knowledge, versie 2.1.** Effective date 2 februari 2026, goedgekeurd 9 september 2025. PDF via https://iapp.org/certify/body-of-knowledge-aigp. 4 domeinen (I-IV).

**ISACA AAIA Exam Content Outline.** https://www.isaca.org/credentialing/aaia/aaia-exam-content-outline. 3 domeinen: 33%, 46% en 21%. Op de pagina staat geen versienummer of ingangsdatum.

**ISACA AAIR Exam Content Outline.** https://www.isaca.org/credentialing/aair/aair-exam-content-outline. 3 domeinen: D1 37%, D2 AI Life Cycle Risk Management 21%, D3 AI Risk Program Management 42%. Er staat geen versienummer bij. Sommige secundaire bronnen nummeren D2 en D3 andersom. Wij volgen de officiële pagina.

**ITIL AI Governance (Version 5), PeopleCert.** https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-ai-governance-version-5-4234. PeopleCert publiceert geen exam outline met genummerde domeinen. De pagina noemt acht onderwerpen onder "What will you learn?". Wij hebben die in paginavolgorde genummerd als LT1-LT8. Die nummering is van ons en niet van PeopleCert. Daarom hebben alle ITIL-rijen de status te_verifieren.

**Algoritmekader (BZK).** Zie de statusnotitie hieronder. De lijst met vereisten en maatregelen is gehaald uit de front matter (`id`, `title`, `onderwerp`) van `docs/voldoen-aan-wetten-en-regels/{vereisten,maatregelen}/*.md` in https://github.com/MinBZK/Algoritmekader (main, laatste commit 2026-10-29). De aantallen zijn vergeleken met de live site: 62 vereisten en 108 maatregelen, gelijk aan de repository.

**AI-BOK.** `AI-BOK-Core/knowledge-areas.csv`, `AI-BOK-Core/failure-modes.csv` en de templatekoppen in `ai-bok-templates.md`.

## Statusnotitie Algoritmekader (B-101)

- **GitHub-repository** MinBZK/Algoritmekader: door de eigenaar gearchiveerd op 2 november 2026 en nu alleen-lezen. De laatste commit (29 oktober 2026, #884) is "Stop met publiceren op GitHub Pages". In het commitbericht staat dat het Algoritmekader nu op algoritmes.overheid.nl/nl/algoritmekader staat. De oude adressen op minbzk.github.io sturen door. De laatste tag is v2.5.2 (6 augustus 2026). Er is geen GitHub-release.
- **Website**: wordt onderhouden, maar als onderdeel van het Algoritmeregister (https://algoritmes.overheid.nl/nl/algoritmekader). Volgens de releasenotes van de site is het Algoritmekader op 20 augustus 2026 volledig samengevoegd met het Algoritmeregister en was de integratie op 2 september 2026 afgerond. Op 15 september 2026 kwam er een chatbot bij. Op 27 oktober 2026 kwam de beslishulp AI-verordening terug, met zoeken en CSV-export van tabellen. De vorm `/algoritmekader` zonder `/nl/` toonde nog "versie 2.5 (24 maart)". Op de nieuwe pagina staat geen versienummer.
- **Conclusie**: het Algoritmekader is niet stopgezet. Het beheer is verhuisd van een openbare GitHub-repository naar het platform algoritmes.overheid.nl. De laatste openbaar versioneerbare bron is v2.5.2 plus de commits tot 29 oktober 2026. Latere inhoudelijke wijzigingen zijn alleen via de site te volgen, bijvoorbeeld met de CSV-export van de maatregelen.

## Methode

1. De externe identifiers en namen komen alleen uit de genoemde primaire bronnen. Niets is uit het geheugen aangevuld.
2. De koppeling met AI-BOK is een analytisch oordeel van de auteur op basis van de KA- en FM-beschrijvingen in AI-BOK Core. Relatiewaarden:
   - `equivalent`: dezelfde scope en hetzelfde doel;
   - `deels`: substantiële overlap, maar één van beide is breder of smaller;
   - `ondersteunt`: draagt bij aan de AI-BOK-eenheid zonder die af te dekken.
3. Een `status` van `geverifieerd` betekent dat id en naam van het externe item op 2026-11-24 bij de primaire bron zijn gecontroleerd. Het zegt niet dat de koppeling extern is gevalideerd. `te_verifieren` betekent dat de externe structuur niet officieel is gepubliceerd of niet kon worden bevestigd.
4. **fm-mit**: per FM één MIT-subdomein, het subdomein dat het best past. Alternatieven staan in `note`. Per FM is er hoogstens één illustratief incident, en alleen als het record is geopend. Bij 11 FM's is geen passend gedocumenteerd incident gevonden. Daar zijn de incidentvelden leeg.
5. **kg-certificeringen**: alleen op domeinniveau. Per KA zijn er 0-n rijen. Een ontbrekende combinatie betekent geen relevante overlap.
6. **algoritmekader-brug**: per vereiste of maatregel één of twee KA's, gescheiden door `;`, met de primaire KA eerst. `relation` slaat op de primaire KA. `template` is alleen ingevuld als een AI-BOK-template direct als bewijs- of werkdocument dient. `ak_categorie` is het type (vereiste of maatregel) plus de onderwerpen uit het Algoritmekader.

## Licentie

Deze crosswalk-bestanden vallen, net als AI-BOK Core, onder CC BY 4.0 (Jan Willem van Veen, AI-BOK). Namen en identifiers van taxonomieën van derden (MIT AI Risk Repository, AIID, OECD AIM, IAPP, ISACA, PeopleCert/AXELOS, Algoritmekader) worden alleen gebruikt om ernaar te verwijzen. Er is niets overgenomen buiten namen, nummers en titels. Beschrijvingen, prestatie-indicatoren en examenteksten zijn niet gekopieerd. Merknamen (AIGP, AAIA, AAIR, ITIL) zijn van hun eigenaars. De Algoritmekader-titels zijn overheidsinformatie van het Ministerie van BZK.

## Beperkingen

- Het zijn koppelingen van één auteur, zonder onafhankelijke review. Behandel ze als startpunt.
- MIT: de taxonomie heeft geen eigen versienummer. Bij een nieuwe repositoryversie moeten de subdomeinnamen opnieuw worden gecontroleerd. Veel AI-BOK-FM's zijn agent- of OT-specifiek en vallen daardoor ruim onder 2.2 of 7.3. `deels` overheerst daarom.
- Incidenten zijn illustraties en geen bewijs van oorzaak. Een deel van de OECD-records stamt uit 2026 en steunt op één bron. AIID 159 is afgewaardeerd.
- ISACA en IAPP herzien hun outlines periodiek. Voor ISACA ontbreekt een versienummer, dus de raadpleegdatum geldt als versie.
- ITIL AI Governance (Version 5) heeft geen officiële domeinindeling. De LT-nummers zijn eigen nummering.
- De Algoritmekader-mapping is gemaakt op de repository-inhoud van 29 oktober 2026. Wijzigingen op de site na die datum zijn niet verwerkt. Templates zijn alleen ingevuld waar het verband duidelijk is.
- Niet bereikt of niet bruikbaar: de IAPP-pagina stuurt door naar een pdf (die is gelezen). EchoLeak (CVE-2025-32711) heeft in AIID geen incidentnummer, alleen rapport 5307. Het is daarom niet gebruikt.

## Deel B: normen, rollen, zelfevaluatie

Stand: 24 november 2026. Concept voor AI-BOK v1.6; review door de auteur nodig vóór publicatie.

## Bestanden

| Bestand | Backlog | Inhoud | Rijen |
|---|---|---|---|
| `iso42001.csv` | B-096 | Clausules 4 tot en met 10, beheersgebieden A.2 tot en met A.10 en 38 beheersmaatregelen van Annex A, gekoppeld aan KG1 tot en met KG13 | 278 |
| `nist-ai-rmf.csv` | B-096 | Functies en categorieën GOVERN 1-6, MAP 1-5, MEASURE 1-4 en MANAGE 1-4 | 60 |
| `csa-aicm.csv` | B-096 | 18 domeinen van de CSA AI Controls Matrix (alleen domeinniveau) | 28 |
| `eu-ai-act.csv` | B-096 | Artikelen van Verordening (EU) 2024/1689 zoals gewijzigd bij (EU) 2026/1744 | 60 |
| `rollen-crosswalk.csv` | B-097 | 22 rollen naar CEN CWA 18398:2026, IAPP-categorie en SFIA 9-codes, plus CWA-profielen zonder AI-BOK-rol | 43 |
| `zelfevaluatie.json` | B-099 | 164 ja/nee-vragen per KG en niveau, met metadata en aggregatieregel | 164 vragen |
| `zelfevaluatie.xlsx` | B-099 | Zelfde vragen met antwoordkolom, tabblad Metadata en tabblad Score (formules) | 164 vragen |

CSV: UTF-8, kommagescheiden, met kopregel. Kolommen van de B-096-bestanden: `ka_urn, ka_code, framework, framework_version, ref_id, ref_title, relation, status, note`. Een rij is één koppeling tussen een kennisgebied en een referentie; een referentie kan dus op meer rijen staan.

## Bronnen

| Bron | Versie en datum | Gebruik | Bereikbaar |
|---|---|---|---|
| AI-BOK Module 2, §2.7 (mapping naar ISO/IEC 42001 en naar Europese rolprofielen) | v1.5-tekst, stand november 2026 | Rol naar clausule en Annex A; rol naar CWA, SFIA en IAPP | ja |
| AI-BOK Module 3, §3.3.9 (5) clausulemapping KG x ISO/IEC 42001 x NIST AI RMF | idem | KG-koppelingen ISO en NIST (functieniveau) | ja |
| AI-BOK Module 3, §3.3.8 regelgevingstraceerbaarheid, EU-kruistabel | wijzigingslog tot 2026-11-23 | KG-koppelingen EU AI Act | ja |
| AI-BOK Module 3, §3.4.1-§3.4.9 volwassenheidsmodel | idem | Zelfevaluatievragen | ja |
| `AI-BOK-Core/knowledge-areas.csv`, `roles.csv` | huidige stand | URN's, namen, primaire rollen per KG | ja |
| ISO/IEC 42001:2023(E), first edition 2023-12, inhoudsopgave (preview via standards.iteh.ai) | 2023-12 | Nummering en titels clausules 4-10 | ja |
| iso.org en ISO OBP | | Controle Annex A | nee (HTTP 403) |
| NIST, *NIST AI RMF to ISO/IEC FDIS 42001 AI Management system Crosswalk* (airc.nist.gov) | FDIS-stand | Nummers en korte titels van de Annex A-maatregelen (via de gelijk genummerde Annex B) | ja |
| NIST AI 100-1, *AI RMF 1.0* (nvlpubs.nist.gov) | januari 2023 | Categorieteksten GOVERN, MAP, MEASURE, MANAGE (letterlijk, publiek domein) | ja |
| CSA, AI Controls Matrix-pagina's en blog v1.1 (cloudsecurityalliance.org) | v1.1 van 22 juni 2026, 247 control objectives, 18 domeinen | Versie en deel van de domeinnamen | ja, maar zonder volledige domeinlijst |
| CSA, Cloud Controls Matrix v4.1 (cloudsecurityalliance.org) | v4.1 | 17 domeinen en afkortingen waarop AICM voortbouwt | ja |
| SFIA Foundation, *Illustrative levelled role archetypes for CWA 18398 AI Professional Role Profiles mapped to SFIA* (sfia-online.org) | 2026 | Lijst van de 37 CWA-profielnamen per familie (zonder profielnummers) | ja |
| SFIA 9, *All skills A-Z* (sfia-online.org) | SFIA 9 | Controle van alle 37 gebruikte vaardigheidscodes | ja |
| IAPP, *AI Governance Skills Framework* (iapp.org) | 30 september 2026 | Acht profielcategorieën en twee groepen executive functions | ja |
| CEN CWA 18398:2026 zelf | | Profielnummers | niet geraadpleegd; CEN-nieuwsbericht 2 september 2026 noemt geen profielen |
| EUR-Lex, Verordening (EU) 2026/1744 | | Artikeltekst | nee (lege respons); bestaan en datum (24 juli 2026) via zoekresultaten |

## Methode

1. **ISO/IEC 42001.** Basis is de KG-tabel in Module 3 §3.3.9 (relatie `deels`). Daarnaast zijn koppelingen afgeleid via de rollen: is rol Rn primaire rol van een KG (`knowledge-areas.csv`) en draagt Rn volgens de tabel in Module 2 §2.7 bij aan een clausule, dan krijgt die KG een koppeling met relatie `ondersteunt`. De beheersmaatregelen van Annex A erven de KG-koppelingen van hun beheersgebied. Subclausules zonder koppeling staan er met een lege `ka_urn`, zodat de lijst van clausules compleet is.
2. **NIST AI RMF.** De koppeling op functieniveau komt uit Module 3 §3.3.9. De toewijzing op categorieniveau is door de samensteller gemaakt binnen die functiekoppeling, op basis van de letterlijke categorietekst. Eén aanvulling: KG9 bij GOVERN 6 (supply chain), op grond van de KG9-indicator voor niveau 3 in §3.4.7.
3. **CSA AICM.** Het boek koppelt AICM alleen aan KG9 en KG10 (Module 1). De koppeling per domein is een voorstel van de samensteller en moet nog worden beoordeeld.
4. **EU AI Act.** Elke rij uit de EU-kruistabel van §3.3.8 die naar een artikel van de AI-verordening verwijst, is per artikel en KG uitgesplitst. Rijen over AVG, DSA, DMA, Data Act, NIS2 en DORA zijn weggelaten, behalve waar de rij een AI Act-artikel noemt (CRA-rij: art. 15 en 42). Hoofdstuk III en hoofdstuk V staan als hoofdstuk, omdat de matrix ze niet uitsplitst.
5. **Rollen.** De tabel in Module 2 §2.7 is omgezet naar één rij per combinatie van rol en profiel. `relation`: `equivalent` (een-op-een), `deels` (het boek zegt deels, of de rol dekt een deel van het profiel), `raakvlak` (R18 heeft geen direct profiel) en `geen AI-BOK-rol`. De CISO-organisatie staat als extra rij zonder `role_urn`. De zeven CWA-profielen zonder AI-BOK-rol staan als rijen met lege `role_urn`; hun namen zijn bevestigd in de SFIA-lijst van 37 profielen, hun nummers zijn afgeleid uit het nummerpatroon in Module 2.
6. **Zelfevaluatie.** De vragen zijn alleen afgeleid uit Module 3: niveau 1 uit §3.4.1 (kenmerkvragen; `ja` bevestigt niveau 1), niveau 2 tot en met 5 uit de bewijsrubric van §3.4.9 (één vraag per D, M en L) en, op niveau 2, één vraag uit de indicatoren van §3.4.7. Elke vraag noemt het bewijsitem uit de rubric. De aggregatieregel (organisatieniveau = minimum over de KG's, geen opwaartse middeling) en de staleness-defaults staan in de metadata. De xlsx berekent per KG het hoogste niveau waarvoor alle positieve vragen tot en met dat niveau `ja` zijn. Het organisatieniveau is het minimum daarvan.

### Statuswaarden

- `bevestigd`: nummer en titel zijn gecontroleerd tegen een primaire bron.
- `bron_boek`: overgenomen uit het boek zoals de opdracht vroeg en niet opnieuw tegen de externe bron gecontroleerd.
- `te_verifieren`: niet te bevestigen met een bereikbare primaire bron.

Aantallen `te_verifieren` (in rijen): `iso42001.csv` 211 (alle rijen voor de 9 beheersgebieden en 38 maatregelen van Annex A), `csa-aicm.csv` 19 (13 van de 18 domeinen), `rollen-crosswalk.csv` 7 (profielnummers van de CWA-profielen zonder AI-BOK-rol), `nist-ai-rmf.csv` 0, `eu-ai-act.csv` 0 (alle rijen `bron_boek`).

## Licentie

De AI-BOK-inhoud in deze bestanden (KG- en rolkoppelingen, relaties, toelichtingen en zelfevaluatievragen) valt onder CC BY 4.0, met naamsvermelding van Jan Willem van Veen, AI-BOK. Kaders van derden worden alleen genoemd met naam, versie en identificatie. Van ISO/IEC 42001 staan alleen nummers en korte titels in de bestanden en geen normtekst; de norm blijft auteursrechtelijk beschermd (© ISO/IEC). De CSA AICM, CEN CWA 18398, de IAPP-profielen en SFIA vallen onder de licenties van hun uitgevers; SFIA-codes en IAPP-categorienamen staan alleen als verwijzing. De NIST-categorieteksten zijn publicaties van de Amerikaanse overheid (publiek domein) en staan letterlijk in de bestanden. De samenvattingen van AI Act-artikelen in `eu-ai-act.csv` zijn eigen omschrijvingen uit het boek.

## Beperkingen

- De relaties (`equivalent`, `deels`, `ondersteunt`) zijn indicatief en vervangen geen normtekst. Gebruik in een audit pas na controle tegen de actuele tekst, zoals Module 3 §3.3.9 ook aangeeft.
- De nummers en titels van Annex A komen uit een NIST-crosswalk met de FDIS-versie. De nummering lijkt overeen te komen met de definitieve norm (38 maatregelen, A.2 tot en met A.10), maar is niet tegen de gepubliceerde ISO-tekst gecontroleerd. De Engelse titels van de beheersgebieden ontbreken; daar staat de Nederlandse aanduiding uit het boek.
- Op ISO-niveau levert de afleiding via rollen veel `ondersteunt`-rijen op, omdat beheersmaatregelen de koppelingen van hun gebied erven. Filter op `relation = deels` voor de kernkoppeling uit het boek.
- CSA AICM: alleen 5 van de 18 domeinnamen zijn in een AICM-bron van CSA bevestigd (MDS, I&S, IAM, DSP, STA). De rest is overgenomen van CCM v4.1, waarop 17 van de 18 AICM-domeinen volgens CSA teruggaan; de AICM-spreadsheet zelf was niet te downloaden. Het boek noemt AICM v1.0 (243 maatregelen); de actuele versie is v1.1 (247). Bij de volgende bijwerking van Module 1 moet die versie mee.
- CWA 18398: de profielnummers voor de 30 gekoppelde profielen komen uit het boek. In een bereikbare bron zijn alleen de namen bevestigd. Module 2 spreekt van zeven families; de SFIA-pagina toont acht kopjes (Development en Operations apart). Bij de definitieve CWA-tekst controleren.
- IAPP: de categorienamen zijn bevestigd. De toewijzing per rol komt uit het boek. "Geen eigen categorie" (R17, R21) is zo overgenomen.
- EU AI Act: de artikelnummers en KG-koppelingen volgen het boek. De geconsolideerde tekst op EUR-Lex was niet bereikbaar. Ontwerprichtsnoeren (art. 6) en het FRIA-model (art. 27, lid 5) zijn concepten en geen vastgesteld recht.
- Zelfevaluatie: het resultaat geeft een richting en is geen bewijs (§3.4.6). De scoringsregel per KG in de metadata is een afleiding van de samensteller uit §3.4.9. Een auditklare claim vraagt per bewijsitem een artefactreferentie, een actualiteitscontrole en een toereikendheidsoordeel. De Engelse vragen zijn werkvertalingen.
