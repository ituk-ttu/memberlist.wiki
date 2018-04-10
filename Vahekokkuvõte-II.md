# II iteratsiooni plaan

+ Ruumide ligipääsuõiguste kuvamine, muutmine
+ Sisse logimine, autentimine
+ Erinevad vaated sõltuvalt staatusest
+ Liikmete sorteerimine, filtreerimine jms
+ Liikme profiil täpsema info vaatamiseks
+ Ajalugu
+ Testimine

# Burndown chart
![](https://imgur.com/ZpDuVJe.png)

# Raport iga liikme tehtud tööde kohta alates teise iteratsiooni algusest

## Krõõt 

+ Ülesannete loomine (trello)
+ Vahekokkuvõtte + burndown charti koostamine
+ Muudatuste ajalugu (backend)
+ Uste lisamine (backend)
+ Ukseõiguste lisamine/muutmine/pärimine (backend)


## Johannes 

+ Autentimine, magic linkga sisse logimine (backend+frontend)
+ Kasutaja profiil, ajaloo kuvamine (front)
+ Ukseõiguste kuvamine, uste lisamine (front)

## Martin

+ Automaattestid (backend)
+ Käsitsi testmine
+ Ukseõiguste refaktoreerimine, et saaks paremini ajalugu jälgida (backend)

# Lühike ülevaade projekti seisust ja tekkinud probleemidest

## Projektiseis

Kasutaja saab magic linkiga sisse logida ja näha liimete nimekirja. Nimekirjast saab liikuda valitud liikme profiilile ning vaadata tema andmeid, ukseõigusi ja muudatuste ajalugu ning infot redigeerida.
Kasutaja saab vaadata ukseõigusi omavate liikmete nimekirja ning sealt konkreetsete õiguste järgi inimesi otsida.
Kasutaja muutmise loogika frontendis muutus a sellest pole veel uut versiooni.

## Probleemid

+ Lombok lakkas vahepeal töötamast, dunno why :D <- plugin oli aegunud
+ Frontendile pole automaatteste
+ Autentimine võttis kauem aega, kui arvasime
+ Encodinguga on mingi bugi, pole UTF-8 (võibolla Johannese arvuti viga)

# Retro

soon to be released
