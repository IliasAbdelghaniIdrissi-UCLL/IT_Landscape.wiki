# 1. **Inleiding tot Docker**   

## _Wat is docker en voor wat wordt het gebruikt?_     
Ontwikkelaars hebben de mogelijkheid om applicaties en hun afhankelijkheden te verpakken in zogenaamde 'containers' aan de hand van Docker. Het vaak voorkomende probleem in de IT-wereld: "It works on my machine" waarbij code perfect werkt op de laptop van de ontwikkelaar, maar op de test- of productieserver crasht door eventuele verschillen in het besturingssysteem of ontbrekende software. Docker zorgt namelijk voor een oplossing hiervoor aan de hand van images. 

#### _Het verschil tussen een image en een container_    
Het is cruciaal om te weten wat de verschillen zijn tussen containers en images om te begrijpen wat ze effectief doen. 

* De image: Het is een alleen-lezen (read-only) bestand die fungeert als de blauwdruk van een programma. het is een gestandaardiseerd en geïsoleerd pakket waarbij alles wat de applicatie nodig heeft erin wordt gestopt.
* De Container: Het levende, draaiende proces dat wordt aangemaakt door docker bij een aanvraag om een image te starten.


![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/Docker_Logo.png)




#### _De aanloop naar Docker: Waarom het IT-landschap moest veranderen_

Virtual Machines (VM) is een virtuele versie van een fysieke computer die zich gedraagt als een compleet eigen apparaat. Vóór het gebruik van Docker werden via VM's applicaties vaak geïsoleerd. Er was nood aan verandering door de volgende bijbehorende nadelen:

* Trage opstarttijden
* Zwakke portability
* Snelle verbruik van geheugen en opslag door elk OS (Inefficiënt recourses gebruik)

Containers gebruiken geen zware hypervisor, maar een lichtgewicht Container Engine (Docker). Dit maakt ze veel efficiënter. Enkele voordelen van Docker in vergelijking met VM's:

* Efficiëntie en scaling: makkelijk en snel op- en afschalen.
* Geïsoleerd en consistent: overal draaien de applicaties exact hetzelfde.
* Sterke portability: uniforme werking over verschillende omgevingen.


![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/vm-docker5.png)


# 2. **Installatie-instructies Docker**

## Stap 1: Ga naar de [website](https://www.docker.com/products/docker-desktop/) van Docker en download Docker Desktop, beschikbaar voor Mac, Linux en Windows. 

![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%201.png)

## Stap 2: Voer het gedownloade installatiebestand uit. Volg vervolgens de stappen op het scherm:

### Configuratie Docker
![Configuratie Docker](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%202%20-%20configuration.png)
### Installatie gelukt
![Installatie gelukt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%203%20-%20succeeded.png)
### Linux updaten indien nodig
![Linux updaten](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%204%20-%20linux.png)
### Linux up to date
![Linux](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%204%20-%20linux%20update%20completed.png)
### Bijna klaar!
![Bijna klaar!](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%205%20%3D%20service%20agreement.png)
### Welcome to Docker!
![Docker](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%205%20-%20welcome%20to%20Docker.png)


# 3. Basiscommando's Docker

## De onderstaande basiscommando's zijn toegepast aan de container die te vinden is op de [Docker 101 tutorial](https://www.docker.com/101-tutorial/) webpagina.

### Commando: docker run -dp 80:80 docker/getting-started
![Docker run](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20run.png)

**_Uitleg commando:_**

Dit commando maakt op basis van de image (docker/getting-started) een nieuwe container aan en start deze direct op.

**_belangrijke onderdelen & opties:_**

* -d of --detach: de container zal hierdoor in de achtergrond draaiien.
* -p 80:80 of --publish: koppeling met een netwerkpoort.
* docker/getting-started: naam van de image die Docker zal uitvoeren.


**Bijbehorende runnende container in Docker Desktop**
![Container running](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20running.png)

### Commando: docker Start [naam_container]
![Docker Start](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20start.png)

**_Uitleg commando:_**

Opstarten van een eerder gestopte container. Het hervat een bestaande container, maakt geen nieuwe aan.

**_belangrijke onderdelen & opties:_**

* -a of --attach: Koppelt de terminal met opstartende container voor toonbare outputs/logs.
* -i of --interactive: interactieve commando's.


### Commando: docker build -t [naam_applicatie] .
![Docker build](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20%20build%20-t.png)

**_Uitleg commando:_**

Op basis van een teksbestand genaamd de Dockerfile, bouwt dit een nieuwe Docke-image aan.

**_belangrijke onderdelen & opties:_**

* -t [naam_applicatie] of --tag: naamgeving image.
* . (de punt): Geeft de 'build context' aan. Opsporing Dockerfile; gebruik adhv de bestanden in deze map om de image te bouwen.


### Commando: docker images -a
![Docker images](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20images%20-a.png)

**_Uitleg commando:_**

Overzicht van de Docker-images op de locale systeem.

**_belangrijke onderdelen & opties:_**

* -a of --all: forceert Docker om alle images te tonen.

### Commando: docker container stats
![Docker container stats](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20container%20stats.png)

**_Uitleg commando:_**

Voor alle draaiende containers is er een continu verversend dashboard met het recourcegebruik, waaronder het CPU-gebruik, zichtbaar.

**_belangrijke onderdelen & opties:_**

* --no-stream: Snapshot in plaats van een continu verversend dashboard.

### Commando: docker info
![Docker info](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20info.png)

**_Uitleg commando:_**

Overzicht van systeembrede informatie over de Docker-installatie.

**_belangrijke onderdelen & opties:_**

* -f of --format: output formatteren indien het gebruiken van gegevens in een script.

### Commando: docker login -u [naam]
![Docker login](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20login%20-u.png)

**_Uitleg commando:_**

Login op een Docker-registry om private images te kunnen publiceren.

**_belangrijke onderdelen & opties:_**

* -u [naam]: Aangeven van de gebruikersnaam.

### Commando: docker ps -a
![Docker ps](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20ps%20-a.png)

**_Uitleg commando:_**

Toont een lijt van containers.

**_belangrijke onderdelen & opties:_**

* -a of --all: Toont ook alle gestopte of vastgelopen containers.

### Commando: docker version
![Docker version](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20version.png)

**_Uitleg commando:_**

Toont de exacte versie van de Docker Client.


### Commando: docker rm -f [naam_container]
![Docker rm](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20rm%20-f.png)

**_Uitleg commando:_**

Verwijdert een specifieke container van de harde schijf.

**_belangrijke onderdelen & opties:_**

* -f of --force: Normaal zou een container eerst moeten stoppen met de commande _docker stop_ voordat het mogelijk is om het te kunnen verwijderen. Met de -f optie is dat echter niet nodig. 


# 4. Dockerfile

Een Dockerfile is een tekstbestand dat alle instructies bevat om een Docker image te bouwen. De tekstbestand heeft altijd dezelfde naam, namelijk Dockerfile, en heeft bijgevolg geen extensie (.txt, ...). De Dockerfile fungeert als een blauwdruk die de omgevingsconfiguratie (beheer van specifieke instellingen voor verschillende operationele omgevingen) automatiseert, zodanig dat de applicatie volledig functioneert op elke hardware- of cloudomgeving. 

#### Dockerfile
![Dockerfile](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/-Dockerfile.png)

### Custom Dockerfile + uitleg:

**FROM node:22**

* Bepaling van de starting basis-image. (moderne nodje.js)

**WORKDIR /mijn-project**

* Aanmaken van de actieve map binnen de container waarin de applicatie zal fungeren.

**COPY package.json ./**

* Kopiëren van het bestand: package.json naar de werkmap in de container.

**RUN npm install**

* Tijdens het bouwen van de image wordt deze commando uitgevoerd om alle benodide pakketjes te installeren.

**COPY . .**

* Kopiëren van de resterende applicatiecode naar de map in de container.

**EXPOSE 8080**

* Om via de browser de applicatie te kunnen openen. Container krijgt informatie dat poort 8080 open moet.

**CMD ["node", "app.js"]**

* Finale taak zodanig dat de applicattie opstart zodra de container zal runnen.


# 5. Docker Compose

Docker compose is een tool voor het definiëren van multi-container applicaties. Bij complexe applicaties is er sprake van meerdere onderdelen; een webserver, een database,... Docker compose stelt men in staat om de controle over de hele applicatiestack te vereenvoudigen in plaats van elke container afzonderlijk te beheren. Docker compose zorgt ervoor dat verschillende containers dus beheerd kunnen worden als 1 applicatie. Simpelweg gezegd is Docker Compose de universele afstandsbediening waarmee je alle losse onderdelen van je applicatie met slechts één druk op de knop tegelijk opstart en laat samenwerken als één geheel. 

### Belangrijke Docker compose kenmerken:
* YAML-configuratiebestand =  één configuratie: Alle services en netwerken worden beheert in dit configuratiebestand.
* Slechts één commando nodig om alles één keer op te starten.

![inhoud yml bestand](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/dockercompose%20yml%20file.png)

_Ontleden van compose.yaml bestand met bijbehorende uitleg:_


* **web**: applicatie
* build: image moet gebouwd worden door Docker adhv de Dockerfile.
* ports: regeling netwerkverkeer.
* environment: regeling omgevingsvariabelen.
* **redis**: Snelle, in-memory datastore om gegevens tijdelijk op te slaan.
* image:redis:alpine: Docker haalt een kant-en-klare redis image op vanaf Docker Hub.

Op basis van de lokale bestanden bouwt de script de webapplicatie en downloadt een redis-database. Het script ervoor zorgt dat de applicatie verbinding kan maken met de database nadat beide componenten, de web service en de redis service, tegelijkertijd worden opgestart.


