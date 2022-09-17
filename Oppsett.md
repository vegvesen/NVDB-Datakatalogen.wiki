Oppsett av programvare og innstillinger for kjøring av prosessene

# Lokal klone av GitHub-repo for NVDB Datakatalogen
Alle nødvendige filer ligger lagret på GitHub-repositoriet for NVDB Datakatalogen: https://github.com/vegvesen/NVDB-Datakatalogen. En lokal klone av dette repositoriet er nødvendig for kjøring. For enklest mulig kjøring av prosessene anbefales på det sterkeste å bruke samme lokale sti som har vært brukt i utviklingen: `C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen`.

# Lokal klone av SOSI-Modellregister
I trinnene 9 og 13 oppdateres SOSI-Modellregister sitt Subversionrepository. En lokal klone av dette repositoriet er nødvendig. For enklest mulig kjøring av prosessene anbefales på det sterkeste å bruke samme lokale sti som har vært brukt i utviklingen: `C:\DATA\Subversion\SOSI Modell\`. 
Oppskrift på nedlasting av lokal klone for SOSI-modellregister finnes i veilederen [Installasjon av nødvendig programvare for arbeid med SOSI-produktspesifikasjoner](http://sosi.geonorge.no/veiledere/installasjonsveileder/index.html).

# Innstillinger for scriptene
Alle VBScript ligger som .vbs-filer på området ["Script" i GitHub-repositoriet](https://github.com/vegvesen/NVDB-Datakatalogen/tree/master/Script). _Her ligger også en del eldre og utdaterte script!_ 
I hovedprosjektet for Enterprise Architect er de relevante scriptene kobla opp fra Script-området i den lokale klonen av GitHub-repositoriet. 
Innstillingene for scriptene ligger i hovedsak i samlescriptet [`NVDB._parametre`](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Script/_parametre.vbs), men noen få ytterliggere innstillinger finnes i enkelte script. Blant annet finnes en sti til innstillinger for ShapeChange i prosedyren `runSC`under samlescriptet [`NVDB._felles`](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Script/_felles.vbs).

> NB! Dersom den lokale klonen er satt opp på området `C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen` skal scriptene kunne kjøres uten endringer. 

Korrekt versjon for NVDB Datakatalogen, samt korrekt sti til Access-databasen må angis, se parametrene `FC_version` og `FC_db`:

`const FC_version = "2.29"`

`const FC_db = "C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen\Access\NVDB_Datakatalogen_V229.mdb"`
 
# ShapeChange
ShapeChange er et Java-basert program, som krever en JAVA Runtime Engine (JRE) for å kjøre. 
Miljøvariabel for JRE må være satt på maskinen, og navnet må samsvare med parameteren `JRE` i samlescriptet [`NVDB._parametre`](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Script/_parametre.vbs):

`const JRE ="JAVA"`

Korrekt sti og versjonert hovedfil for ShapeChange må samsvare med parameteren `ShCh`i samlescriptet [`NVDB._parametre`](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Script/_parametre.vbs):

`const ShCh ="C:\Programfiler\ShapeChange-2.11.0\ShapeChange-2.11.0.jar"`

Videre er innstillinger for selve ShapeChange angitt i filen `ShapeChangeConfiguration.xml`, som ligger i mappen [`SC\config`](https://github.com/vegvesen/NVDB-Datakatalogen/tree/master/SC/config). 
> NB! I denne filen er det flere innstillinger som viser til områder under `C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen`. 

Navnet på `inputFile` i filen `ShapeChangeConfiguration.xml` må samsvare med parameteren `scProject` i samlescriptet [`NVDB._parametre`](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Script/_parametre.vbs):

`<parameter name="inputFile" value="C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen\SC\SC_NVDB.qea"/>`

`const scProject = "SC_NVDB.qea"`



