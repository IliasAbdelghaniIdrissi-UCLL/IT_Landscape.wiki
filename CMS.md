# 1. Inleiding CMS - Drupal

Aan de hand van een CMS (Content Management System) is men in staat om, zonder enige technische kennis van programmeertalen of code, toch een eenvoudige website op te bouwen. In dit onderdeel zal er gebruik worden gemaakt  van een veilig en flexibel CMS, genaamd Drupal. Door middel van Content Types en Views is Drupal in staat om complexe data te structureren. 

Belangrijke concepten voor Drupal:

* Achterliggende programeertaal: PHP is de codetaal die de logica van de website afhandelt en op de server draait.
* Enkele populaire gebruikers van Drupal: Website voor VDAB (vdab.be), afdelingswebsites van NASA, Universiteiten (UGent, KU Leuven Harvard University).
* Editors: Voor de tekst wordt er gebruikgemaakt van CKEditor 5 en voor de pagina-opbouw is er sprake van een Layout Builder.

![logo](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/Wordmark2_blue_RGB(1).png)

# 2. Opstart-instructies

### Stap 1: Voorbereiding
[[Download Docker Desktop|DOCKER#2-installatie-instructies-docker]] en open het programma zodanig dat het op de achtergrond runt.

### Stap 2: Maak een Folder met een .yml bestand aan.
   1. Maak een nieuw, leeg folder aan.
   2. Maak een nieuw tekstbestand aan in deze folder en noem dit exact _docker-compose.yml_.
![YML File](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/yml%20file.png)

### Stap 3: Inhoud _docker-compose.yml_ bestand
   1. Open het _docker-compose.yml_ bestand met een teksteditor (notepad++, Visual Studio Code,...)
   2. Plak in dit bestand de YAML-configuratie uit deze [bron](https://hub.docker.com/_/drupal/). Let op! YAML is gevoelig voor spaties, behoud de exacte structuur en sla dit bestand vervolgens op.
![inhoud yml bestand](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/dockercompose%20yml%20file.png)

### Stap 4: Start de containers
   1. Open je terminal in dezelfde map.
   2. Start de container via deze terminal aan de hand van de volgende commando uit te voeren:
* docker-compose up -d

![docker-compose up](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20compose%20up%20terminal.png)

_Container zichtbaar via Docker Desktop_
![Docker Desktop](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/desktop%201.png)

### Stap 5: Installeer Drupal
   1. Voer de volgende commando's uit in je PowerShell van het project:
* Update indien nodig: _docker exec myproject composer self-update --2_
* Blokkade voor oude code: _docker exec myproject composer config --global policy.advisories.block false_
* Installeer Drupal (versie 9): _docker exec myproject install-drupal 9.x-dev_
![installatie Drupal](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/docker%20exec%20myproject.png)


### Stap 6: Aan de slag!
### Ga in de webbrowser naar http://localhost:8080

### _Volg vervolgens de volgende stappen:_

1. Kies een taal
![taal](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/choose%20language.png)
2. Kies een profiel
![profiel](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/choose%20profile.png)
3. Verifieer benodigdheden (automatisch)
4. Zet de database op (gevolgd door automatische installatie van de site)
![database ](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/Set%20up%20database.png)
5. Configureer de site
![Configureer ](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/configure%20site.png)
Welcome!
![Welcome](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/welcome!.png)

# 3. Mijn cv-pagina

### Stap 1. Maak de content type CV aan.
_Navigeer naar structure_
![structure](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/structure.png)
![Content types](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/content%20types.png)
![add](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20content%20type.png)
![cv](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/cv%20content.png)

### Stap 2. fields aanmaken voor periode, school en soort ervaring.
![add field](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20field.png)
![add field](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20field2.png)
![add field](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20field%203.png)
![periode](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/periode.png)
Let op met de reference type (taxonomy) voor de field _soort ervaring_
![soort ervaring](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/soort%20ervaring.png)
![soort ervaring](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/soort%20ervaring%20reference%20type.png)
alle fields:
![alle fields](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/manage%20fields1.png)

### Stap 3. Categorieën aanmaken: Structure --> taxanomy 
![taxanomy](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/taxonomy.png)
![vocabolary](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20vocabolary.png)
_CV Categorieën_
![CV Categorieën](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20term.png)


### Stap 4. CV Data invoeren - Content > Add content > CV per item
![content](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/content%20in%20cv.png)

### Stap 6. Opmaken via Views
![view](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20view.png)
![view 2](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20view2.png)
![starten view](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/view%20starten.png)
Header toevoegen
![Header](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/add%20header.png)
![Header text](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/header%20text.png)
Format aanpassen: Format - fields - add soort ervaring, School, Periode en Body
![format](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/Format%20-%20fields%20-%20add.png)

### Stap 6. Toevoegen thema

**Download een thema (dit geval: Bootstrap) via de officiele [Drupal Themes pagina](https://www.drupal.org/project/project_theme)**

# Resultaat

![cv1](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/finale%20cv1.png)
![cv2](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/finale%20cv2.png)


