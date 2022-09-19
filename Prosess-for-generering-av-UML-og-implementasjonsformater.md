Ved bruk av EA 15: EA bør være satt til å bruke Jet 4.0, og MaxLocksPerFile i Registry bør være juster opp til f.eks. 25000.
https://support.microsoft.com/en-us/help/815281/-file-sharing-lock-count-exceeded-error-message-during-large-transacti

***
**0. Forberedelser**
- [ ] 0.1. Kopier denne siden til et GitHub issue, for oppfølgning

Siste versjon av NVDB Datakatalogen i Accessformat må ligge på angitt mappe (f.eks `C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen\Access\`) og med angitt navn (f.eks. `NVDB_Datakatalogen_V229.mdb`). Navn og versjonsangivelse må oppdateres i scriptet `NVDB._parametre`).
- [ ] 0.2 Kopier Accessbase til riktig mappe, med korrekt navn 
- [ ] 0.3 Angi korrekt versjonsnummer i parametrene `FC_version` og `FC_db` i scriptet `NVDB._parametre`

***

**1. Oppdatering av UML-modell for NVDB Datakatalogen**
- [ ]  1.1 Datatyper (Scriptet `Dakat2UML 1_Datatyper`)
- [ ]  1.2 Vegobjekttyper (Scriptet `Dakat2UML 2_Objekttyper`)
- [ ]  1.3 Egenskapstyper (Scriptet `Dakat2UML 3_Egenskapstyper`)
- [ ]  1.4 Kodelister (Scriptet `Dakat2UML 4_Kodelister`) **NB! Stopper flere ganger og må startes på nytt uten noen forklaring**
- [ ]  1.5 Kodelisteverdier (Scriptet `Dakat2UML 5_Kodelisteverdier`)
- [ ]  1.6 Assosiasjoner (Scriptet `Dakat2UML 6_Assosiasjoner`)
- [ ]  1.7 Diagrammer - maskinelt (Scriptet `Dakat2UML 7_Diagrammer`)
- [ ]  1.9 Eksporter diagrammer for manuell gjennomgang: Velg pakken `Vegobjekttyper` og kjør scriptet `DOC Export diagrams as images`
- [ ]  1.10 Diagrammer - manuell gjennomgang og oppretting
- [ ]  1.11 Eksporter nye diagrammer: Velg pakken `Vegobjekttyper` og kjør scriptet `DOC Export diagrams as images`

**2. XMI-filer for UML-modellen (GitHub)**
- [ ]  2.1 Sett opp versjonshåndtering og korrekt XMI-fil for nye objekttyper `[ID].xml`
- [ ]  2.2 Eksporter oppdaterte XMI-filer for alle pakker (`Publish - Batch Export Controlled Packages`)
- [ ]  2.3 Lag Commit, og dytt XMI-filer og diagrammer opp til Github. NB! Pass på å få med filer for nye objekttyper!

***

**3. Oppdatering av SOSI-versjon av UML-modellen**
- [ ] 3.1 NB! Pass på at `_AbstrakteKlasser` ligger direkte under NVDB, ikke under NVDB Datakatalogen. Ellers blir den sletta automatisk!
- [ ] 3.2 Pakker (Scriptet `DakatUML2SOSI_1_Pakker`)
- [ ] 3.3 Klasser (Scriptet `DakatUML2SOSI_24_Klasser`)
- [ ] 3.4 Attributter (Scriptet `DakatUML2SOSI_35_Attributter`)
- [ ] 3.5 Doble geometriegenskaper (Scriptet `DakatUML2SOSI_36_Fix_Geometriattributter`)
- [ ] 3.6 Assosiasjoner (Scriptet `DakatUML2SOSI_6_Assosiasjoner`)
- [ ] 3.7 Legg til nivå for abstrakte klasser (Scriptet `DakatUML2SOSI_61_AbstrakteKlasser`)
- [ ] 3.8 Sjekk at assosiasjoner finnes, og kjør eventuelt scriptene  `DakatUML2SOSI_6_Assosiasjoner` og `DakatUML2SOSI_61_AbstrakteKlasser` på nytt!
- [ ] 3.9 Diagrammer (Scriptet `DakatUML2SOSI_7_Diagrammer`)

**4. XMI-filer for SOSI-UML-modellen (GitHub)**
- [ ] 4.1 Legg _AbstrakteKlasser under NVDB Datakatalogen, så den inngår i XMI-eksport og subversion-pakka
- [ ] 4.2 Eksport til XMI-filer for GitHub (Scriptet `DakatUML2SOSI_8_XMI`)
- [ ] 4.3 Sjekk eksport av oppdatert XMI for Abstrakte klasser
- [ ] 4.4 Dytt SOSI-XMI-filer til GitHub

**5. GML-applikasjonsskjema (GitHub)**
- [ ] 5.1 Flytt problempakkene Dokumentasjon og Kommentar til pakken Problempakker.
- [ ] 5.2 Velg pakken NVDB Datakatalogen og generer GML-applikasjonsskjema for alle pakker (Scriptet `DakatUML2SOSI2GML_0_Enkeltskjema`)
- [ ] 5.3 Manuell generering for Dokumentasjon og Kommentar. **NB! Lar seg ikke gjøre, ukjent årsak.**
- [ ] 5.4 Sjekk validering av alle filene i en XML-editor
- [ ] 5.5 Lag Commit, og dytt til GitHub 
- [ ] 5.6 Flytt problempakkene Dokumentasjon og Kommentar tilbake til NVDB Datakatalogen

**6. PropertySetDefinitions for IFC (GitHub)**
- [ ] 6.1 Generer IFC-PSD (Scriptet `NVDB2IFCPSD`)
- [ ] 6.2 Sjekk validering av alle filene i en XML-editor
- [ ] 6.3 Lag Commit, og dytt til GitHub

**7. og 8. OWL-ontologier (GitHub, BitBucket, ontologiserver og GraphDB)**
- [ ] 7.1 Generer OTL (Scriptet `NVDB2OWL_0_KunOTL`)
- [ ] 7.2 Sjekk syntaksfeil: Spesielt linjeskift for `tv16255`
- [ ] 7.3 Generer vegobjekttypekategorier (Scriptet `NVDB2OWL_1_Vegobjekttypekategorier`)
- [ ] 8.1 Generer kategorivise OTL (utenfor EA, Pythonscriptet `nvdbKategoriOTL.py`)
- [ ] 8.2 Lag Commit, og dytt til GitHub
- [ ] 8.3 Kopier filer til lokal BitBucket-klone
- [ ] 8.4 Lag Commit, og dytt til BitBucket
- [ ] 8.5 Kjør oppdatering til ontologiserver og GraphDB (evt be noen gjøre det)

**9. Oppdatering av SOSI-versjon i SOSI-modellregister (SVN):**
- [ ] 9.1 Endre versjonskontroll fra lokal XMI til SOSI-SVN (med filnavn NVDB Datakatalogen [versjonsnummer]) for hovedpakken NVDB Datakatalogen
- [ ] 9.2 Sjekk inn til SVN
Utenfor EA, i utforsker og vha Git-klient:
- [ ] 9.3 Lag kopi av gammel `NVDB Datakatalogen.xml` til `NVDB Datakatalogen [versjonsnummer]` og sjekk inn på SVN
- [ ] 9.4 Slett gammel `NVDB Datakatalogen.xml` og sjekk inn på SVN
- [ ] 9.5 Lag kopi av ny `NVDB Datakatalogen [versjonsnummer].xml` til `NVDB Datakatalogen.xml` og sjekk inn på SVN
- [ ] 9.6 Slett `NVDB Datakatalogen [versjonsnummer].xml` og sjekk inn på SVN
I EA:
- [ ] 9.7 Endre versjonskontroll tilbake fra SOSI-SVN til lokal XMI for hovedpakken NVDB Datakatalogen
- [ ] 9.8 Flytt `_AbstrakteKlasser` tilbake til direkte under NVDB, ikke under NVDB Datakatalogen

***

**10.-12. Produktspesifikasjoner ut fra kategori (GitHub og SVN)**
- [ ] 10.1 Opprett ny hovedpakke under "SOSI Produktspesifikasjoner" (under NVDB Datakatalogen)
- [ ] 10.2 Generering av kategorivise pakker med tilhørende klasser (Scriptet `DakatUML2SOSIPS_1_Klasser_i_kategorier`). Genererer da pr i dag to pakker: Objektliste ferdigvegsdata for hhv SVV og Nye Veier.
- [ ] 10.3 Innsnevring av egenskaper og tillatte verdier ut fra koblingstabeller (Scriptet `DakatUML2SOSIPS_2_Egenskaper_og_verdier`)
- [ ] 10.4 Opprydding i arv og assosiasjoner (Scriptet `DakatUML2SOSIPS_3_Arv_og_assosiasjoner`)
- [ ] 11.1 Eksport av XMI og generering av GML-skjema (Scriptet `DakatUML2SOSIPS_4_XMI_og_GML`)
- [ ] 11.2 Sjekk validering `NB! Fjern skjema for abstrakte klasser og SOSI Felles dersom de er med. Skal ikke være med!`
- [ ] 11.4 Lag commit, og dytt til GitHub
- [ ] 12.1 Sjekk ut pakken `SOSI Produktspesifikasjoner\Statens vegvesen\ObjektlisteFerdigvegsdata`
- [ ] 12.2 Flytt den nye hovedpakken til SVN-pakken
- [ ] 12.3 Sjekk inn til SVN

***
Ferdig!
***