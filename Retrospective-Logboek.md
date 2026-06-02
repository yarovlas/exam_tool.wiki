# Retrospectief Logboek

- **Datum:** 2026-05-19
- **Sprint / Iteratie:** 2

## Doel

Terugblik op sprint 2: basis examplanning (database + API) en het examvenster in de UI, inclusief opslag en herladen van gegevens.


## Wat Ging Goed

- ***Yaro***: Examvenster en dashboardflow werkend; openen via kalender of + Nieuw Examen; gegevens kunnen worden opgeslagen en teruggeladen.  
- ***Illia***: Database en backend-basis neergezet (PostgreSQL, exam_planning-tabel, healthcheck, eerste create/list API). 

## Wat Kon Beter

- ***Yaro***: PO-feedback uit de sprint review kwam laat: in het examvenster ontbreekt nog de mogelijkheid om een beoordelaar toe te voegen.  
- ***Illia***: Kleuring van examencellen volgens legenda ontbreekt; visuele status is nog niet consistent. 

## Inzichten / Oorzaken

- 21 werkitems gesloten; story points staan slechts bij een deel ingevuld (60 SP), waardoor voortgang minder goed vergelijkbaar is. 
- Statusupdates kwamen in batches; registratie kan directer. 
- Commitgeschiedenis in de repo is minimaal (alleen initial commit), wat traceability beperkt. 

## Actiepunten

| # | Actie | Eigenaar | Vervaldatum | Status |
|---|-------|---------|------------|--------|
| 1 | Beoordelaar toevoegen bij een examen in het examvenster. | Yaro | 2026-06-02 | open |
| 2 | Examencellen kleuren volgens legenda in het planningsoverzicht. | Illia | 2026-06-02 | open |
| 3 | Story points consequent invullen en commits/PR’s koppelen aan werkitems. | Team | 2026-06-02 | open |


## Retrogeschiedenis (Recente samenvattingen)

- 2026-05-19 — Sprint 2: examplanning-basis en examvensterflow opgeleverd; aandacht voor visuele status, beoordelaar-koppeling en traceability. 

---


# Retrospectief Logboek

- **Datum:** 2026-06-01
- **Sprint / Iteratie:** 3

## Doel

Terugblik op sprint 3: examplanning uitbreiden van basis-aanmaak naar volledig beheer, inclusief bewerken/verwijderen van examens, beoordelaarsbeheer, uitgebreidere database-tabellen en import van statische gegevens.

## Wat Ging Goed

- ***Yaro***: ExamensView uitgebreid met detailweergave, bewerken en verwijderen van geplande examens. Dashboard toont geplande examens beter met statuslabels, kalender-indicatoren en validatie bij het aanmaken van examens.
- ***Illia***: Backend verder uitgebreid met update/delete endpoints voor examplanning, CRUD voor beoordelaars en koppeling tussen examens en beoordelaars. Database uitgebreid met tabellen voor producten, studenten, beoordelaars en exam assignments. Importscript voor statische referentiedata toegevoegd.

## Wat Kon Beter

- ***Yaro***: De beoordelaarsfunctionaliteit is backend-technisch aanwezig, maar de UI voor beoordelaars en het koppelen van beoordelaars in het examvenster moet nog verder worden uitgewerkt.
- ***Illia***: Door meerdere databasewijzigingen en importscripts ontstond extra afstemming rond constraints, poorten en initialisatie. Dit kan eerder getest worden met een vaste test-/migratieflow.
- ***Team***: Werkitems, commits en PR’s zijn beter zichtbaar dan in sprint 2, maar backlog-updates en story points moeten nog consequenter worden bijgehouden.

## Inzichten / Oorzaken

- Sprint 3 liet zien dat de examplanning niet alleen een kalenderfunctie is, maar een beheerproces met wijzigen, verwijderen, beoordelaars, studenten en opdrachten.
- De backend liep vooruit op sommige UI-onderdelen: beoordelaarsbeheer en koppelingen bestaan al technisch, maar zijn nog niet volledig zichtbaar voor de eindgebruiker.
- Er zijn meer commits en PR’s gemaakt dan in sprint 2, waardoor traceability verbeterde. Toch blijft het belangrijk om werkitems direct te koppelen aan commits/PR’s.
- Database-import en migraties vragen om extra aandacht, omdat kleine configuratieverschillen invloed hebben op de hele applicatie.

## Actiepunten

| # | Actie | Eigenaar | Vervaldatum | Status |
|---|-------|---------|------------|--------|
| 1 | Beoordelaarstypes visueel onderscheiden met duidelijke kleuren in de interface. | Yaro | 2026-06-09 | open |
| 2 | Backendstructuur verder verbeteren en consistenter opbouwen voor toekomstige uitbreidingen. | Illia | 2026-06-09 | open |

## Retrogeschiedenis (Recente samenvattingen)

- 2026-05-19 — Sprint 2: examplanning-basis en examvensterflow opgeleverd; aandacht voor visuele status, beoordelaar-koppeling en traceability.
- 2026-06-01 — Sprint 3: examplanning uitgebreid met bewerken/verwijderen, beoordelaars-backend, database-uitbreiding en import van statische data; aandacht voor UI-koppeling, migratietesten en backlogdiscipline.