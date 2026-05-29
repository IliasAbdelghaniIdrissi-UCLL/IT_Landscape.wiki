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
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%202%20-%20configuration.png)
### Installatie gelukt
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%203%20-%20succeeded.png)
### Linux updaten indien nodig
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%204%20-%20linux.png)
### Linux up to date
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%204%20-%20linux%20update%20completed.png)
### Bijna klaar!
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%205%20%3D%20service%20agreement.png)
### Welcome to Docker!
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/install%205%20-%20welcome%20to%20Docker.png)


# 3. Basiscommando's Docker






