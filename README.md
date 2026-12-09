# TGNotícies

Projecte acadèmic del mòdul 0373. El web simula un mitjà digital de notícies locals de Tarragona.

## Objectiu i públic

L'objectiu és oferir informació de proximitat amb un llenguatge clar. El públic principal són les persones que viuen, estudien o treballen a Tarragona.

## Estructura

- `index.html`: portada i notícies destacades.
- `noticies.html`: llistat i resum de les notícies.
- `qui-som.html`: objectiu, valors i horari de la redacció.
- `contacte.html`: formulari amb consentiment explícit.
- `privacitat.html`: política de privacitat i informació sobre galetes.
- `css/style.css`: tots els estils del lloc.
- `media/img`: imatges locals utilitzades al web.
- `docs`: planificació, prototip i comprovacions.
- `docs/publicar-github-pages.md`: passos bàsics per publicar el projecte.

## Decisions tècniques

El web utilitza etiquetes semàntiques com `header`, `nav`, `main`, `section`, `article`, `aside` i `footer`. Només hi ha un `h1` principal a cada pàgina. El disseny s'adapta amb CSS Grid, Flexbox i dues media queries senzilles.

Les metadades inclouen el joc de caràcters, la configuració responsive, una descripció diferent per pàgina, autor i instruccions per als cercadors. La portada incorpora dades estructurades de Schema.org amb el tipus `NewsMediaOrganization`.

No s'utilitzen galetes, analítica ni JavaScript. Per això no cal un bàner de galetes. El formulari demana consentiment abans de poder-se enviar i, com que és un projecte estàtic, obre el programa de correu de l'usuari amb `mailto`.

## Abans de publicar

1. Substituir `https://exemple.cat/` a les dades estructurades i al `sitemap.xml` pel domini real.
2. Validar tots els HTML a <https://validator.w3.org/>.
3. Validar el CSS a <https://jigsaw.w3.org/css-validator/>.
4. Publicar la carpeta en un allotjament estàtic, per exemple GitHub Pages.
5. Afegir al lliurament l'enllaç publicat, el prototip i el vídeo personal.

## Crèdits de les imatges

- `amfiteatre-tarragona.jpg`: Michael Sch., domini públic, Wikimedia Commons.
- `rambla-nova-tarragona.jpg`: Carme Ribes Moreno, CC BY-SA 3.0, Wikimedia Commons.
- `port-tarragona.jpg`: Wikimedia Commons.
- `industria-tarragona.jpg`: recurs que ja formava part del projecte inicial.

Aquest és un projecte fictici. Les notícies i les dades de contacte no són reals.
