# 1. Inleiding tot MongoDB

### Wat is MongoDB?

MongoDB is een open source NoSQL-database die data opslaat in flexiebele, op JSON-lijkende documenten. Hierdoor is er sprake van een flexibel, dynamisch en zeer aanpasbaar schema waarbij velden per document kunnen verschillen. Deze NoSQL-database is ideaal voor grote hoeveelheden ongestructureerde data vanwege de hoge prestaties in de lees- en schrijfacties.

Enkele voordelen:

* Schaalbaarheid: Toevoegen van servers om belasting te verdelen.
* Ontwikkelaarsvriendelijk: Data worden opgeslagen in een formaat die herkenbaar is voor de meeste programmeurs. (lijken op objecten die in programmeertalen (zoals JavaScript/Node.js) worden gebruikt.).
* replicatiefuncite: hoge beschikbaarheid.

![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/MongoDB_Logo.svg.png)

### Praktische toepassingen

* Content Management Systemen ([[CMS|CMS]])
* Real-time Analytics
* E-commerce productcatalogus

# 2. Installatie MongoDB

### Stap 1: Voorbereiding (indien nodig)
[[Download Docker Desktop|DOCKER#2-installatie-instructies-docker]] en open het programma zodanig dat het op de achtergrond runt.

### Stap 2: Maak een Folder met een .yml bestand aan
   1. Maak een nieuw, leeg folder aan.
   2. Maak een nieuw tekstbestand aan in deze folder en noem dit exact _docker-compose.yml_.
   3. Open het _docker-compose.yml_ bestand met een teksteditor (notepad++, Visual Studio Code,...)
   4. Plak in dit bestand de YAML-configuratie uit deze [bron](https://hub.docker.com/_/mongo). Let op! YAML is gevoelig voor spaties, behoud de exacte structuur en sla dit bestand vervolgens op.
![yaml bestand](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/yaml%20bestand.png)

### Stap 3: Start de containers
   1. Open je terminal in dezelfde map.
   2. Start de container via deze terminal aan de hand van de volgende commando uit te voeren:
* docker-compose up -d
![docker-compose up](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20docker%20up.png)

_Container zichtbaar via Docker Desktop_
![Docker Desktop](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/desktop%20db.png)

## Commando's voor het beheren van een MongoDB container:

### Bekijk draaiende containers:
* Commando: docker ps
![docker ps](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/y%20dockerps.png)

### Bekijk MongoDB logs:
* Commando: docker logs <container_naam_of_id>
* In ons geval: docker logs 8fb08e48efec
![logs](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/y%20dockerlogs.png)

### Stop de container:
* Commando: docker stop <container_naam_of_id>
* In ons geval: docker stop 8fb08e48efec
![stop](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/y%20dockerstop.png)

### Herstarten van de database container
* Commando: docker start <container_naam_of_id>
* In ons geval: docker start 8fb08e48efec
![start](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/y%20dockerstart.png)

## Mongo Express
**Bij het navigeren naar http://localhost:8081/ in onze browser komen we terecht bij de Mongo Express interface. Eerst en vooral krijgen we een pop-up waarbij we moeten inloggen met de volgende gegevens:**

* Gebruikerssnaam: mongoexpressuser
* Wachtwoord: mongoexpresspass

![login](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/login%20localhost.png)

### _Mongo Express interface_
![interface_](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/pagina%20na%20login.png)

# 3. MongoDB-beheer

## Schaalbaarheid, Hoogbeschikbaarheid, Back-ups en Herstel 

### Schaalbaarheid 
Serververdeling bij het gebruik van lees-acties heeft als gevolg dat de database veel sneller reageert onder zware belasting.

### Hoogbeschikbaarheid
De applicatie heeft geen downtime als de hoofdserver uitvalt aangezien er automatisch een nieuwe hoofdserver word gekozen
### Het maken van een Back-up
Binnen de draaiende container is het door het mongodump commando uit te voeren het mogelijk om een back-up te maken van de data.

* commando: docker exec 8fb08e48efec mongodump --username root --password example --authenticationDatabase admin --archive=/dump.gz --gzip
* commando: docker cp 8fb08e48efec:/dump.gz ./lokale_backup.gz
![Back-up](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20backup.png)

### Restore- herstellen van een back-up
Maak gebruik van de mongorestore om een al gemaakte back-up terug te zetten in de Docker-container.

* commando: docker cp ./lokale_backup.gz 8fb08e48efec:/dump.gz
* commando: docker exec 8fb08e48efec mongorestore --username root --password example --authenticationDatabase admin --gzip --archive=/dump.gz
![restore](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/y%20restore.png)

## Gebruik van Docker Volumes voor persistente opslag

### 1. Pas de de Dockerfile aan (_Volumes: -./data:/data/db!_).

![Dockerfile](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/DFA.png)

### 2. Start de container via deze terminal aan de hand van de volgende commando uit te voeren:
* docker-compose up -d
![docker-compose up](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20docker%20up.png)

### 3. Navigeer naar http://localhost:8081/.
![localhost](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/localh.png)

### 4. Druk voor local op de blauwe _Create database_ knop met een bijbehorende naam.
![dbtest](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20testdb.png)

### 5. Druk op _test_db_.
![testdb](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20druk.png)

### 6. Creëer een collection met een bijbehorende naam.
![collections](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/collections.png)

### 7. Druk op de groene _New Document_ know en pas het aan.
![New Document](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20pasaan.png) ![test](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20opdracht%20test.png)

### 8. Test de persisente
**Voer de commando's _docker-compose down_ en vervolgends _docker-compose up -d_ uit.**
![test](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20test.png)

### 9. De persistente test is voltooid indien test_db nog aanwezig is.

![resultaat](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/zy%20resultaat.png)


