NB! For å unngå minneproblemer med EA 15: EA bør være satt til å bruke JEt 4.0, og MaxLocksPerFile i Registry bør være juster opp til f.eks. 25000.
https://support.microsoft.com/en-us/help/815281/-file-sharing-lock-count-exceeded-error-message-during-large-transacti

***
**Forberedelser**
- [ ] Kopier denne siden til et GitHub issue, for oppfølgning

Siste versjon av NVDB Datakatalogen i Accessformat må ligge på angitt mappe (f.eks C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen\Access\) og med angitt navn (f.eks. NVDB_Datakatalogen_V229.mdb). Navn og versjonsangivelse må oppdateres i scriptet `NVDB._parametre`).
- [ ] Kopier Accessbase til riktig mappe, med korrekt navn 
- [ ] Angi korrekt versjonsnummer i parametrene `FC_version` og `FC_db` i scriptet `NVDB._parametre`

**Original Datakatalog:**
- [ ]  Datatyper (Scriptet `Dakat2UML 1_Datatyper`)
- [ ]  Vegobjekttyper (Scriptet `Dakat2UML 2_Objekttyper`)
- [ ]  Egenskapstyper (Scriptet `Dakat2UML 3_Egenskapstyper`)
- [ ]  Kodelister (Scriptet `Dakat2UML 4_Kodelister`) **NB! Stopper flere ganger og må startes på nytt uten noen forklaring**
- [ ]  Kodelisteverdier (Scriptet `Dakat2UML 5_Kodelisteverdier`)
- [ ]  Assosiasjoner (Scriptet `Dakat2UML 6_Assosiasjoner`)
- [ ]  Diagrammer - maskinelt (Scriptet `Dakat2UML 7_Diagrammer`)
- [ ]  Diagrammer- manuell gjennomgang
- [ ]  Eksportere nye diagrammer
- [ ]  Sette opp versjonshåndtering og korrekt XMI-fil for nye objekttyper
- [ ]  Eksportere oppdaterte XMI-filer
- [ ]  Dytte XMI-filer og diagrammer opp til Github

***

**SOSI-versjon:**
- [ ] NB! Pass på at `_AbstrakteKlasser` ligger direkte under NVDB, ikke under NVDB Datakatalogen. Ellers blir den sletta automatisk!
- [ ] Pakker (Scriptet `DakatUML2SOSI_1_Pakker`)
- [ ] Klasser (Scriptet `DakatUML2SOSI_24_Klasser`)
- [ ] Attributter (Scriptet `DakatUML2SOSI_35_Attributter`)
- [ ] Doble geometriegenskaper (Scriptet `DakatUML2SOSI_36_Fix_Geometriattributter`)
- [ ] Assosiasjoner (Scriptet `DakatUML2SOSI_6_Assosiasjoner`)
- [ ] Legg til nivå for abstrakte klasser (Scriptet `DakatUML2SOSI_61_AbstrakteKlasser`)
- [ ] Sjekk resultat og kjør eventuelt scriptene  `DakatUML2SOSI_6_Assosiasjoner` og `DakatUML2SOSI_61_AbstrakteKlasser` på nytt!
- [ ] Diagrammer (Scriptet `DakatUML2SOSI_7_Diagrammer`)
- [ ] Legg _AbstrakteKlasser under NVDB Datakatalogen, så den inngår i XMI-eksport og subversion-pakka
- [ ] Eksport til XMI-filer for GitHub (Scriptet `DakatUML2SOSI_8_XMI`)
- [ ] Sjekk eksport av oppdatert XMI for Abstrakte klasser
- [ ] Dytte SOSI-XMI-filer til GitHub

**SOSI-versjon i SOSI-modellregister:**
- [ ] Endre versjonskontroll fra lokal XMI til SOSI-SVN (NVDB Datakatalogen [versjonsnummer]) for hovedpakken NVDB Datakatalogen
- [ ] Sjekke inn til SVN
- [ ] Lag kopi av gammel 'NVDB Datakatalogen.xml' til 'NVDB Datakatalogen [versjonsnummer]' og sjekk inn på SVN
- [ ] Slette gammel 'NVDB Datakatalogen.xml' og sjekk inn på SVN
- [ ] Lag kopi av ny 'NVDB Datakatalogen [versjonsnummer].xml' til 'NVDB Datakatalogen.xml' og sjekk inn på SVN
- [ ] Slette 'NVDB Datakatalogen [versjonsnummer].xml' og sjekk inn på SVN
- [ ] Endre versjonskontroll tilbake fra SOSI-SVN til lokal XMI for hovedpakken NVDB Datakatalogen
- [ ] Flytt _AbstrakteKlasser tilbake til direkte under NVDB, ikke under NVDB Datakatalogen

**GML-applikasjonsskjema:**
- [ ] Flytt problempakker til egen pakke: Dokumentasjon og Kommentar.
- [ ] Velg pakken NVDB Datakatalogen og generer GML-applikasjonsskjema for alle pakker (Scriptet `DakatUML2SOSI2GML_0_Enkeltskjema`)
- [ ] Manuell generering for Dokumentasjon og Kommentar. **NB! Lar seg ikke gjøre, ukjent årsak.**
- [ ] Sjekk validering
- [ ] Lag Commit, og dytt til GitHub 
- [ ] Flytt problempakker tilbake til NVDB Datakatalogen: Dokumentasjon og Kommentar.

**OWL**
- [ ] Generer OTL (Scriptet `NVDB2OWL_0_KunOTL`)
- [ ] Sjekk syntaksfeil: Spesielt linjeskift for `tv16255`
- [ ] Generer vegobjekttypekategorier (Scriptet `NVDB2OWL_1_Vegobjekttypekategorier`)
- [ ] Generer kategorivise OTL (utenfor EA, Pythonscriptet `nvdbKategoriOTL.py`)
- [ ] Lag Commit, og dytt til GitHub

**Produktspesifikasjoner ut fra kategori**
- [ ] Opprett ny hovedpakke under "SOSI Produktspesifikasjoner" (lokalt)
- [ ] Generering av kategorivise pakker med tilhørende klasser (Scriptet `DakatUML2SOSIPS_1_Klasser_i_kategorier`)
- [ ] Innsnevring av egenskaper og tillatte verdier ut fra koblingstabeller (Scriptet `DakatUML2SOSIPS_2_Egenskaper_og_verdier`)
- [ ] Opprydding i arv og assosiasjoner (Scriptet `DakatUML2SOSIPS_3_Arv_og_assosiasjoner`)
- [ ] Export av XMI og generering av GML-skjema (Scriptet `DakatUML2SOSIPS_4_XMI_og_GML`)
- [ ] Sjekk validering `NB! Fjern skjema for abstrakte klasser og SOSI Felles dersom de er med. Skal ikke være med!`
- [ ] Lag Commit, og dytt til GitHub
- [ ] Sjekk ut pakken `SOSI Produktspesifiasjoner\Statens vegvesen\ObjektlisteFerdigvegsdata`
- [ ] Flytt den nye hovedpakken til SVN-pakken
- [ ] Sjekke inn til SVN

