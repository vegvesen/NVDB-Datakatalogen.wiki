NB! For å unngå minneproblemer: EA bør være satt til å bruke JEt 4.0, og MaxLocksPerFile i Registry bør være juster opp til f.eks. 25000.
https://support.microsoft.com/en-us/help/815281/-file-sharing-lock-count-exceeded-error-message-during-large-transacti

***


**Original Datakatalog:**
- [ ] Datatyper
- [ ] Vegobjekttyper
- [ ] Egenskapstyper
- [ ] Kodelister
- [ ] Kodelisteverdier
- [ ] Assosiasjoner
- [ ] Diagrammer - maskinelt
- [ ] Diagrammer - eksport for gjennomgang
- [ ] Diagrammer- manuell gjennomgang
- [ ] Diagrammer - endelig eksport
- [ ] Diagrammer - kopiering til O
- [ ] Eksportere oppdaterte XMI-filer
- [ ] Dytte XMI-filer og diagrammer opp til Github


***

**SOSI-kopi:**
- [ ] Utsjekk av hele grenen "NVDB Datakatalogen" i SOSI-modellregister


- [ ] Generering av full SOSI-kopi (Scriptet NVDB.Dakat2SOSI 1_Konverter) - [parametre](https://www.evernote.com/shard/s95/nl/10393512/3a6917af-a08a-4cd1-90db-dced7f35ab57))
- [ ] I Utforsker: Opprett og send **mappen** "Andre viktige komponenter\NVDB\NVDB Datakatalogen versjon 2.10\" til svn (lag en ny tekstfil for å ha innhold i mappen)
- [ ] Innsjekk av pakkestruktur til SOSI-svn (Scriptet NVDB.VC Add Subpackages)
- [ ] Manuell innsjekk av morpakken "NVDB Datakatalogen versjon 2.10" (Endre navn fra bare "NVDB Datakatalogen")
- [ ] Fjern morpakken "NVDB Datakatalogen versjon 2.10" fra NVDB Datakatalog-modellen
- [ ] Importer morpakken (Get package) "NVDB Datakatalogen versjon 2.10" til "Andre viktige komponenter\NVDB"
- [ ] Slett eldste versjon av foregående versjoner (kun 4 versjoner i pakken)

***

**GML-applikasjonsskjema:**
- [ ] Kjør script NVDB.GML Generer applikasjonsskjema pr vegobjekttype 
- [ ] Manuell endring av SOSIFelles.xsd for Vegreferanse pga duplikate egenskaper og kodelister (https://github.com/vegvesen/NVDB-Datakatalogen/issues/3)
- [ ] Manuell endring av 532.xsd for Vegreferanse pga tomme kodelisteverdier (https://github.com/vegvesen/NVDB-Datakatalogen/issues/4)
- [ ] Generer koblingstabeller (csv) vha scriptet DOC Export mapping files
- [ ] Lag Commit, og dytt til GitHub via GIT Shell


**Objektliste ferdigvegsdata:**
- [ ] Generering av OLFV-SOSI-pakke (Scriptet NVDB.Dakat2SOSI 1_Konverter) - [parametre](https://www.evernote.com/shard/s95/nl/10393512/3a6917af-a08a-4cd1-90db-dced7f35ab57))
- [ ] Innsjekk av pakke til SOSI-svn (SOSI Del 3\Statens vegvesen\ObjektlisteFerdigvegsdata\ObjektlisteFerdigvegsdata_V400.xmi)
- [ ] Importer pakke til "SOSI Del 3\Statens vegvesen\ObjektlisteFerdigvegsdata" 
- [ ] Slett eldste versjon av foregående versjoner (kun 4 versjoner i pakken)
- [ ] Importer pakken til ShapeChange, og generer GML-Applikasjonsskjema
- [ ] Kopier GML-Applikasjonsskjema til korrekt mappe
- [ ] Lag Commit, og dytt til GitHub via GIT Shell









