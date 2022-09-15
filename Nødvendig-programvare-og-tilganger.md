Oversikt over programvare og tilganger som kreves for å kjøre prosessene og oppdatere repositories. Nummerering av trinn viser til [oversiktsfiguren](https://github.com/vegvesen/NVDB-Datakatalogen/blob/master/Wiki/NVDB%20Datakatalogen-Prosess.png).

# Nødvendig programvare for kjøring av tilretteleggingsprosessene:

## Enterprise Architect 
Enterprise Architect er den sentrale komponenten i prosessen. Programvaren er nødvendig for å arbeide med UML-modellene, og for å kjøre de fleste prosesstrinnene vha integrerte VBScript. Enterprise Architect benyttes til UML-modellering av geografisk informasjon både internasjonalt i ISO og OGC, på Europeisk nivå innen INSPIRE, og på nasjonalt nivå innen SOSI-standardisering. Det er derfor den naturlige og mest hensiktsmessige UML-pgogramvaren også for dette arbeidet. 

Hovedprosjektet for NVDB Datakatalogen er pr nå tilrettelagt for versjon 16 av Enterprise Architect.
Sparx Systems sin hovedside for Enterprise Architect versjon 16: https://sparxsystems.com/products/ea/16.0/index.html

## ShapeChange 
ShapeChange er en OpenSource-programvare som er utvikla for omforming fra UML-modeller i henhold til ISO/TC 211-standarder til ulike standardiserte implementasjonsteknologier. I forbindelse med NVDB Datakatalogen benyttes programvaren for generering av GML-implementasjonsskjema (XSD) fra den generelle UML-modellen for NVDB Datakatalogen (trinn 5), og for produktspesifikasjonene (trinn 12).
Siste stabile versjon av programvaren anbefales, og installasjonen må samsvare med parameteren som er angitt i VBScriptet NVDB._parametre. Denne er pr nå angitt for versjon 2.11.0: C:\Programfiler\ShapeChange-2.11.0\ShapeChange-2.11.0.jar

Innstillinger i ShapeChange... ref mappen Config. 

## Python
Et miljø for kjøring av Pyhtoncript er nødvendig for kjøring av siste script (trinn 8) under OWL-tilrettelegging. 

# Nødvendig programvare og tilganger for oppdatering av repositories:

## GIT (F.eks TortoiseGIT eller SourceTree )
For oppdatering GitHub og BitBucket

## Subversion (F.eks TortoiseSVN)
For oppdatering av SOSI-modellregister

# Anbefalt programvare for kontroll av ontologier: OWL-editor

## Protege
Gratis. 

## Topbraid Composer
Gratisversjon. Strengere enn Protege
