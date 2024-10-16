## 1.Lighthouse test ‐ Screenshot score

![Screenshot 2024-10-16 074037](https://github.com/user-attachments/assets/659e71b7-fd7a-4763-915c-74500a75e0b2)

Hoge Accessibility score (95): Dit betekent dat de website goed toegankelijk is voor mensen met een beperking. Elementen zoals kleuren, contrast en de structuur van de pagina zijn waarschijnlijk goed geoptimaliseerd.

Details over de Accessibility check: Er wordt specifiek gewezen op het gebruik van ARIA-attributen. Dit zijn extra attributen in HTML die informatie geven aan screenreaders en andere hulpmiddelen voor mensen met een visuele beperking.

Oplossing: Alt-tekst toevoegen aan alle afbeeldingen.


## 2. Handmatige tests

![Screenshot 2024-10-16 080056](https://github.com/user-attachments/assets/d9e72802-4c57-4cea-81a9-b38187e18ad0)

-> Keyboard navigatie test: Ik heb deze test uitgevoerd door steeds op tab te drukken. Hiermee selecteer je bijv. knoppen en links. Dit werkte goed. Vervolgens heb ik op enter gedrukt om te zien of deze de controls activeert, en het was geslaagd. 

-> Screen reader test: De website heeft een ingebouwde screen reader. Het inschakelen hiervan is heel eenvoudig. Het werkte goed door te klikken op de elementen (dan zie je ook een border om de elementen heen), maar het werkte helaas niet met pijltjes (rechts, links, etc.). 
   - Een ander positief punt is dat je de screenreader eenvoudig kon pauzeren en afspelen.

-> Interactieve elements test:

  - Alle knoppen, links en andere interactieve elementen zijn duidelijk zichtbaar en reageren zoals verwacht.

  - De tekst op knoppen is duidelijk en beschrijvend, waardoor gebruikers gemakkelijk kunnen begrijpen wat er gebeurt als ze op een knop klikken.

  - Er zijn geen verborgen interactieve elementen die moeilijk te vinden zijn voor gebruikers.

-> Headings and landmark test

  - De koppen (h1, h2, h3, etc.) zijn logisch gestructureerd en geven de hiërarchie van de inhoud op de pagina weer.

  - Oriëntatiepunten zoals navigatie, main content en footer zijn duidelijk gemarkeerd, waardoor gebruikers gemakkelijk door de pagina kunnen navigeren.

  - De gebruikte landmarks zijn volgens mij grotendeels in overeenstemming met de WAI-ARIA-richtlijnen. Er waren (zoals eerder genoemd) alleen een paar roles die niet de nodige Aria attributes hadden.





