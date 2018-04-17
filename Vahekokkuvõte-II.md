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

# Raport iga liikme tehtud töö kohta alates teise iteratsiooni algusest

## Krõõt 

+ Ülesannete loomine (trello)
+ Vahekokkuvõtte + burndown charti koostamine
+ Muudatuste ajalugu (backend)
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
Kasutaja saab vaadata ukseõigusi omavate liikmete nimekirja.
Kasutaja muutmise loogika frontendis muutus a sellest pole veel uut versiooni.

## Probleemid

+ Lombok lakkas vahepeal töötamast, dunno why :D <- plugin oli aegunud
+ Frontendile pole automaatteste
+ Autentimine võttis kauem aega, kui arvasime
+ Encodinguga on mingi bugi, pole UTF-8 (võibolla Johannese arvuti viga)

# Retro

### Mis oli hästi?
+ Saime mitu korda kokku ja koos progremine oli produktiivsem
+ Vajalik sai lõpuks tehtud
### Mis oli halvasti?
+ Peamine arendus viimsel nädalal
+ Töö polnud sujuv vaid korraga tehti palju ja siis vahepeal jälle ei tehtud midagi
+ Kuni lõpuni polnud selget pilti, mida täpselt veel teha vaja on, pidevalt oli küsimus kus ja mida teha saab?
+ Teste vähe
+ Demo ei läinud hästi
### Mida edaspidi muuta?
+ Regulaarsed koos progremised ka siis kui pole kohe tähtaeg tulemas?
+ Paneme kohe iteratsiooni alguses täpselt selged taskid paika, et teaks mis toimub
+ Kõik liigutavad oma taske trellos
+ Kõik panevad oma töötunnid kirja, et burndowni saaks paremini teha - kasutame toggle'it
+ Kaitsmise demo rohkem läbi mõelda
### Mis jääb samaks?
+ Kokku saamine esmaspäeval peale 16st
+ Rollid jäävad samaks
