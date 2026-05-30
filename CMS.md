# 1. Inleiding CMS - Drupal


Aan de hand van een CMS (Content Management System) is men in staat om, zonder enige technische kennis van programmeertalen of code, toch een eenvoudige website op te bouwen. In dit onderdeel zal er gebruik worden gemaakt  van een veilig en flexibel CMS, genaamd Drupal. Door middel van Content Types en Views is Drupal in staat om complexe data te structureren. 

Belangrijke concepten voor Drupal:

* Achterliggende programeertaal: PHP is de codetaal die de logica van de website afhandelt en op de server draait.
* Enkele populaire gebruikers van Drupal: Website voor VDAB (vdab.be), afdelingswebsites van NASA, Universiteiten (UGent, KU Leuven Harvard University).
* Editors: Voor de tekst wordt er gebruikgemaakt van CKEditor 5 en voor de pagina-opbouw is er sprake van een Layout Builder.

# 2. Opstart-instructies

### Stap 1: Voorbereiding
[[Download Docker Desktop|DOCKER#2-installatie-instructies-docker]] en open het programma zodanig dat het op de achtergrond runt.

### Stap 2: Folder met een yml bestand aanmaken
   1. Maak een nieuw, leeg folder aan.
   2. Maak een nieuw tekstbestand aan in deze folder en noem dit exact _docker-compose.yml_.
![YML File](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/yml%20file.png)

### Stap 3: Inhoud _docker-compose.yml_ bestand
   1. Open het _docker-compose.yml_ bestand met een teksteditor (notepad++, Visual Studio Code,...)
   2. Plak in dit bestand de YAML-configuratie uit deze [bron](https://hub.docker.com/_/drupal/). Let op! YAML is gevoelig voor spaties, behoud de exacte structuur en sla dit bestand vervolgens op.
![inhoud yml bestand](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/dockercompose%20yml%20file.png)

### Stap 4: Start de container
   1. Open je terminal in dezelfde map.
   2. Start de container via deze terminal aan de hand van de volgende commando uit te voeren:
* docker-compose up -d

![docker-compose up](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20compose%20up%20terminal.png)

### Stap 5: Installeer Drupal
   1. Voer de volgende commando's uit in je PowerShell van het project:
* Update indien nodig: _docker exec myproject composer self-update --2_
* Blokkade voor oude code: _docker exec myproject composer config --global policy.advisories.block false_
* Installeer Drupal (versie 9): _docker exec myproject install-drupal 9.x-dev_
![installatie Drupal](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20exec%20myproject.png)


### Stap 6: Aan de slag!
   1. Ga in de webbrowser naar http://localhost:8080
   2. Login:
   * gebruikersnaam: postgress
   * wachtwoord: example

