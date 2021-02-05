NB! For å unngå minneproblemer: EA bør være satt til å bruke JEt 4.0, og MaxLocksPerFile i Registry bør være juster opp til f.eks. 25000.
https://support.microsoft.com/en-us/help/815281/-file-sharing-lock-count-exceeded-error-message-during-large-transacti

***
**Original Datakatalog:**
- [x]  Datatyper (Scriptet Dakat2UML 1_Datatyper)
- [x]  Vegobjekttyper (Scriptet Dakat2UML 2_Objekttyper)
- [x]  Egenskapstyper (Scriptet Dakat2UML 3_Egenskapstyper)
- [x]  Kodelister (Scriptet Dakat2UML 4_Kodelister) `NB! Stopper flere ganger og må startes på nytt uten noen forklaring`
- [x]  Kodelisteverdier (Scriptet Dakat2UML 5_Kodelisteverdier)
- [x]  Assosiasjoner (Scriptet Dakat2UML 6_Assosiasjoner)
- [x]  Diagrammer - maskinelt (Scriptet Dakat2UML 7_Diagrammer)
- [x]  Diagrammer- manuell gjennomgang
- [x]  Eksportere nye diagrammer
- [x]  Eksportere oppdaterte XMI-filer
- [x]  Dytte XMI-filer og diagrammer opp til Github

***

**SOSI-versjon:**
- [x] NB! Pass på at _AbstrakteKlasser ligger direkte under NVDB, ikke under NVDB Datakatalogen. Ellers blir den sletta automatisk!
- [x] Pakker (Scriptet DakatUML2SOSI_1_Pakker)
- [x] Klasser (Scriptet DakatUML2SOSI_24_Klasser)
- [x] Attributter (Scriptet DakatUML2SOSI_35_Attributter)
- [x] Doble geometriegenskaper (DakatUML2SOSI_36_Fix_Geometriattributter)
- [x] Assosiasjoner (Scriptet DakatUML2SOSI_6_Assosiasjoner)
- [x] Legg til nivå for abstrakte klasser (Scriptet DakatUML2SOSI_61_AbstrakteKlasser)
- [x] Diagrammer (Scriptet DakatUML2SOSI_7_Diagrammer)
- [x] Legg _AbstrakteKlasser under NVDB Datakatalogen, så den inngår i XMI-eksport og subversion-pakka
- [x] Eksport til XMI-filer for GitHub (Scriptet DakatUML2SOSI_8_XMI)
- [x] Sjekk eksport av oppdatert XMI for Abstrakte klasser
 - [x] Dytte SOSI-XMI-filer til GitHub


- [x] Endre versjonskontroll fra lokal XMI til SOSI-SVN (NVDB Datakataloge [versjonsnummer]) for hovedpakken NVDB Datakatalogen
- [x] Sjekke inn til SVN
- [x] Rename og sjekke inn gammel fil NVDB Datakatalogen på SVN til NVDB Datakatalogen [versjonsnummer]
- [x] Rename og sjekke inn ny fil som NVDB Datakatalogen på SVN
- [x] Endre versjonskontroll tilbake fra SOSI-SVN til lokal XMI for hovedpakken NVDB Datakatalogen
- [x] Flytt _AbstrakteKlasser tilbake til direkte under NVDB, ikke under NVDB Datakatalogen

***

**GML-applikasjonsskjema:**

- [x] Flytt problempakker til egen pakke: Dokumentasjon og Kommentar.
- [x] Velg pakken NVDB Dataktalogen og generer GML-applikasjonsskjema for alle pakker (Scriptet DakatUML2SOSI2GML_0_Enkeltskjema)
- [ ] Manuell generering for Dokumentasjon og Kommentar. `NB! Lar seg ikke gjøre, ukjent årsak.`
- [x] Sjekk validering
- [x] Lag Commit, og dytt til GitHub via GIT Shell

**OWL**
- [x] Generer OWL (Scriptet NVDB2OWL_0_Kategorier)
- [x] Lag Commit, og dytt til GitHub via GIT Shell

**Objektliste ferdigvegsdata:**
- [ ] Generering av OLFV-SOSI-pakke (Scriptet NVDB.Dakat2SOSI 1_Konverter) - [parametre](https://www.evernote.com/shard/s95/nl/10393512/3a6917af-a08a-4cd1-90db-dced7f35ab57))
- [ ] Innsjekk av pakke til SOSI-svn (SOSI Del 3\Statens vegvesen\ObjektlisteFerdigvegsdata\ObjektlisteFerdigvegsdata_V400.xmi)
- [ ] Importer pakke til "SOSI Del 3\Statens vegvesen\ObjektlisteFerdigvegsdata" 
- [ ] Slett eldste versjon av foregående versjoner (kun 4 versjoner i pakken)
- [ ] Importer pakken til ShapeChange, og generer GML-Applikasjonsskjema
- [ ] Kopier GML-Applikasjonsskjema til korrekt mappe
- [ ] Lag Commit, og dytt til GitHub via GIT Shell









