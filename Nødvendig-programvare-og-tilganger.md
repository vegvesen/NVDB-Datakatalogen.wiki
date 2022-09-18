Oversikt over programvare og tilganger som kreves for å kjøre prosessene og oppdatere repositories. Nummerering av trinn viser til [oversiktsfiguren](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Wiki/NVDB%20Datakatalogen-Prosess.png).

# Nødvendig programvare for kjøring av tilretteleggingsprosessene:

## Enterprise Architect 
Enterprise Architect er den sentrale komponenten i prosessen. Programvaren er nødvendig for å arbeide med UML-modellene, og for å kjøre de fleste prosesstrinnene vha integrerte VBScript. Enterprise Architect benyttes til UML-modellering av geografisk informasjon både internasjonalt i ISO og OGC, på Europeisk nivå innen INSPIRE, og på nasjonalt nivå innen SOSI-standardisering. Det er derfor den naturlige og mest hensiktsmessige UML-programvaren også for dette arbeidet. 

Hovedprosjektet for NVDB Datakatalogen er pr nå tilrettelagt for versjon 16 av Enterprise Architect.
Sparx Systems sin hovedside for Enterprise Architect versjon 16: https://sparxsystems.com/products/ea/16.0/index.html

## ShapeChange 
ShapeChange er en OpenSource-programvare som er utvikla for omforming fra UML-modeller i henhold til ISO/TC 211-standarder til ulike standardiserte implementasjonsteknologier. I forbindelse med NVDB Datakatalogen benyttes programvaren for generering av GML-implementasjonsskjema (XSD) fra den generelle UML-modellen for NVDB Datakatalogen (trinn 5), og for produktspesifikasjonene (trinn 12).
Siste stabile versjon av programvaren anbefales, og installasjonen må samsvare med parameteren som er angitt i VBScriptet NVDB._parametre. Denne er pr nå angitt for versjon 2.11.0: 

`const ShCh ="C:\Programfiler\ShapeChange-2.11.0\ShapeChange-2.11.0.jar"`

Nedlasting av ShapeChange: https://shapechange.net/get-started/.

NB! Innstillinger i ShapeChange må være satt korrekt. Se informasjon om oppsett: https://github.com/vegvesen/NVDB-Datakatalogen/wiki/Oppsett.

## Python
Et miljø for kjøring av Pyhtoncript er nødvendig for kjøring av siste script (trinn 8) under OWL-tilrettelegging. Eksempler på programpakker er [Microsoft VS Code](https://code.visualstudio.com/) og [Pycharm](https://www.jetbrains.com/pycharm/).

# Nødvendig programvare og tilganger for oppdatering av repositories:

## GIT
For oppdatering av Gitub- og BitBucket-repositories er det nødvendig med en GIT-programvare.
GIT.exe lastes ned fra https://git-scm.com/downloads
Et eksempel på en god klientprogramvare er [TortoiseGIT](https://tortoisegit.org/). Andre klienter, for eksempel [SourceTree](https://www.sourcetreeapp.com/) fungerer sikkert like bra, eller bedre. 

Den lokale klonen av [GitHub-repositoriet](https://github.com/vegvesen/NVDB-Datakatalogen) bør lagres i henhold til angitt [oppsett](https://github.com/vegvesen/NVDB-Datakatalogen/wiki/Oppsett), det vil si under `C:\DATA\GitHub\vegvesen\NVDB-Datakatalogen` for mest  mulig friksjonsfri kjøring. 
I tillegg kreves skrivetilgang til GitHub-repositioriet og til BitBucket-repositoriet som danner grunnlag for publisering av ontologiene. 

## Subversion 
SOSI-modellregister er pr nå basert på versjonshåndtering med Subversion. For oppdatering av modellregisteret (trinn 9 og 13) er det derfor behov for SVN-programvare.Et eksempel på en god klientprogramvare er [TortoiseSVN](https://tortoisesvn.net/). Andre klienter fungerer sikkert like bra, eller bedre. 

Beskrivelse for å sette opp lokal klone av SOSI-Modellregister finnes på http://sosi.geonorge.no/veiledere/installasjonsveileder/index.html
Den lokale klonen av SOSI-modellregisteret  bør lagres i henhold til angitt [oppsett](https://github.com/vegvesen/NVDB-Datakatalogen/wiki/Oppsett), det vil si under `C:\DATA\Subversion\SOSI Modell\` for mest  mulig friksjonsfri kjøring. 
I tillegg kreves skrivetilgang til SOSI-Modellregister - se http://sosi.geonorge.no/veiledere/installasjonsveileder/index.html#_lese_og_skrivetilgang_i_svn.

# Anbefalt programvare for kontroll av filer
## XML-Editor for GML-skjema
Det anbefales å bruke en XML-Editor for kontroll (validering) av GML-skjemaene. To gode programvarer er [Oxygen XML Editor](https://www.oxygenxml.com/) og [Altova XML Spy](https://www.altova.com/xmlspy-xml-editor). 


## OWL-editor for OWL-ontologier
Det anbefales å bruke en OWL-editor for kontroll av genererte ontologier. En mye brukt gratisprogramvare er [Protege](https://protege.stanford.edu/). [TopBraid Composer](https://archive.topquadrant.com/topbraid-composer-install/) er et kommersielt alternativ, der det finnes en gratisversjon med begrenset funksjonalitet. TopBraid Composer er noe strengere på valdering av ontologier, mens Protege er mer intuitiv. Det kan gjerne være nyttig å ha begge tilgjengelig. 

