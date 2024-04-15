## Performance test
<img width="500" alt="Schermafbeelding 2024-04-15 om 12 36 22" src="https://github.com/TomDeeterink1/break-the-web/assets/144009665/164010bc-e71e-4345-be74-bd0670efba74">
<img width="500" alt="Schermafbeelding 2024-04-15 om 12 36 37" src="https://github.com/TomDeeterink1/break-the-web/assets/144009665/8d815b10-31aa-4656-a1c4-a69366ece73e">

### Verschillende Metrics

1. First contentfull paint

"First Contentful Paint" (FCP) is wanneer de eerste zichtbare inhoud op een webpagina verschijnt tijdens het laden. Het geeft aan hoe snel gebruikers iets op de pagina zien. Dit is belangrijk voor een goede gebruikerservaring omdat snellere laadtijden betere betrokkenheid opleveren.

2. Largest contentfull paint

"Largest Contentful Paint" (LCP) meet de laadsnelheid van een webpagina door te kijken naar het moment waarop het grootste zichtbare element op het scherm verschijnt. Dit kan een afbeelding, video of blok tekst zijn. Het geeft aan hoe snel gebruikers de belangrijkste inhoud van de pagina te zien krijgen. LCP is cruciaal voor een goede gebruikerservaring, omdat het helpt bij het beoordelen van de algehele snelheid en responsiviteit van een website.

3. Total blocking time

"Total Blocking Time" (TBT) meet de totale tijd dat een webpagina wordt geblokkeerd voor interactie door de browser tijdens het laden. Dit betekent de tijd tussen het begin van het laden van de pagina en het moment waarop de gebruiker daadwerkelijk met de pagina kan interacteren. Een lage TBT is essentieel voor een vlotte gebruikerservaring, omdat het aangeeft hoe snel een pagina reageert op interacties zoals klikken en scrollen.

4. Cumulative Layout Shift

"Cumulative Layout Shift" (CLS) meet de visuele stabiliteit van een webpagina door te kijken naar onverwachte verschuivingen van inhoud tijdens het laden. Het geeft de cumulatieve impact weer van alle onverwachte lay-outverschuivingen die optreden terwijl een gebruiker de pagina bekijkt. Een lage CLS is belangrijk voor een goede gebruikerservaring, omdat het voorkomt dat gebruikers per ongeluk op verkeerde elementen klikken als gevolg van plotselinge veranderingen in de lay-out.

5. Speed Index

"Speed Index" meet hoe snel de inhoud van een webpagina visueel laadt tijdens het laden. Het geeft een score op basis van hoe snel de belangrijke delen van de pagina verschijnen voor een gebruiker. Een lage Speed Index betekent dat de pagina snel visueel bruikbaar wordt, wat cruciaal is voor een goede gebruikerservaring en het verminderen van frustratie tijdens het browsen.


## Afbeeldingen test
<img width="1249" alt="Schermafbeelding 2024-04-15 om 12 51 57" src="https://github.com/TomDeeterink1/break-the-web/assets/144009665/4404a34b-404c-4099-96c6-8946ab397278">
<img width="881" alt="Schermafbeelding 2024-04-15 om 12 54 38" src="https://github.com/TomDeeterink1/break-the-web/assets/144009665/488e7933-1fcd-4bf7-8512-15a6c0d5ba67">

### Wat gebeurd er bij een error?

Afbeeldingen die een error krijgen worden meestal niet geladen. In sommige gevallen krijg je wel een dummy afbeelding die de error aangeeft.

Probeer altijd je website te testen en images te testen. Meestal ligt het probleem in een klein hoekje.

[Bron](https://blog.imagekit.io/how-to-handle-loading-images-that-may-not-exist-on-your-website-92e6c3c6ea63)

## Custom fonts/icons test

### Custom google fonts

In principe zou je dit zonder problemen kunnen gebruiken voor de meeste sites. Wel is het handig om een standaard fallback te hebben die elke browser kan draaien (bijvoorbeeld arial).

Omdat je met google fonts een `@import` gebruikt is dit niet altijd reliable. Het beste wat je nog altijd kan doen is de fonts downloaden en handmatig inladen.

Zodra custom fonts het niet doen, heb je dus altijd nog een fallback.

[Bron](https://business.trustedshops.com/blog/google-fonts-legal-issues)

### Font awesome en svg's

Font awesome is een van de beste oplossingen om een grote bibliotheek van icons in je website te laden. Hoewel dit een grote partij is, is dit niet altijd de juiste manier om te werken. Sommige browsers laden namelijk niet de icons in van font-awesome en daarom is dit niet betrouwbaar.

Zodra font awesome niet goed ingeladen wordt, blijven er lege ruimtes over waar die icons horen te staan. De website werkt dus wel gewoon.

Wat je wel kan doen is zelf binnen je project custom svg's te gebruiken. Die worden goed ingeladen in 9/10 gevallen, en hier kan je dus meer op vertrouwen.


[Bron](https://forum.bubble.io/t/font-awesome-icons-arent-reliable/16616)
