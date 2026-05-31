# 1. Inleiding CI/CD

### Wat is CI/CD?

**CI (Continuous Integration)** is het process waarbij verschillende ontwikkelaars in staat zin om continu code te wijzigen die vervolgens worden samengevoegd in een gedeelde repository. Deze codes worden automatisch getest en geverifieerd. Na dit proces is er sprake van **CD (Continuous Delivery/Deployment)**. Hierbij worden de geteste en geverifieerde codes klaargezet of direct uitgerold naar een productieomgeving (vb.: Github Packages).

![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/cicd%20image2.webp)

### Voordelen van CI/CD

* Minder menselijke fouten: geautomatiseerde bouw via GitHub Actions.
* Korte release Cycli: Directe aanpassingen door nieuwe features of bugfixes.
* Snellere feedback loop: Directe feedback in de Actions-tab bij een eventuele crash.

# 2. Opzetten van een CI/CD pipeline

### Stap 1: Maak een nieuwe repository aan op GitHub (https://github.com/IliasAbdelghaniIdrissi-UCLL/cicd-opdracht).

![repo](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20repo.png)

### Stap 2: Clone deze repository naar je lokale Computer aan de hand van de volgende commando:

* git clone https://github.com/IliasAbdelghaniIdrissi-UCLL/cicd-opdracht.git 
![clone](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20clone%20repo.png)

### Stap 3: Download de broncode van de Docker [voorbeeldapplicatie](https://docs.docker.com/get-started/workshop/02_our_app/) a.d.h.v. de volgende commando in je terminal uit te voeren:

* git clone https://github.com/docker/getting-started-app.git
![clone](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20clone%20docker.png)

### Stap 4: Kopieer de bestanden in de getting-started-app folder (C:Users\user\getting-started-app) en plak deze in nieuwe aangepaakte project folder (C:Users\user\cicd-opdracht). Let op! de .git (indien niet zichtbaar: view->show hidden items) niet Kopiëren.

![copy](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/inhoud%20copy.png) ![paste](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20inhoud%20paste.png)

### Stap 5: Maak de Dockerfile (C:Users\user\cicd-opdracht).

![Dockerfile](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20dockerfile2.png)
![Dockerfile](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/dockerfile.png)

### Stap 6: Maak een map genaamd _.github_ en in die map, een map genaamd _workflows_.
![mappenstructuur](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/z%20workflows.png)

### Stap 7: Maak het YAML-bestand ([bron](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images#publishing-images-to-github-packages)), genaamd docker-publish.yml, aan in de map workflows.
![yaml bestand](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/Z%20YML%20.png)

### Stap 8: Stuur alles naar de GitHub aan de hand van de volgende commando's in de terminal van het projectmap:
1. Bestanden klaarmaken om te versturen:

   * git add .
![add](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/zx%20gitadd.png)
2. Commit (bericht)

   * git commit -m "Dockerfile, broncode en CI/CD pipeline toevoegen"
![commit](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/zx%20gitcommit.png)
3. Push

   * git push origin main
![push](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/zx%20gitpush.png)

## Resultaat

### [Github link project](https://github.com/IliasAbdelghaniIdrissi-UCLL/cicd-opdracht)

### Interface
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/resultaat3.png)

### Actions
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/Resultaat2.png)
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/resultaat1.png)

### Packages
![alt](https://github.com/IliasAbdelghaniIdrissi-UCLL/IT_Landscape/blob/main/wiki_images/resultaat4.png)


