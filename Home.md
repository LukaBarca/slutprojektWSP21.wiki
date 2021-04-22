Welcome to the slutprojektWSP21 wiki!

v.8 
Planeringen av själva arbetet och valde ämne jag ska designa om!
v.9
Jag påbörjade på mitt ER - diagram och strukturerade upp mina mappar och filer i visual studio code.
v.10
Jag påbörjade på min databas och tog kort på både den och ER-diagrammet.
v.11
Idag påbörjade jag med själva kodningen i Visual studio code. Jag började med att koda så att min hemsida visade upp alla album som finns i min databas. Enligt RESTful Routes så ska action vara index för att visa alla albums. Jag skapade därför en index-slim fil med en GET route som HTTP verb. Alla vanliga länkar på hemsidan som "a href" brukar leda till Get route. Jag implementerade även funktionen som visar upp ett album. Index-filen heter då show och URL routern ska skrivas som /albums/:id (den dynamiska id). När jag då klickar på ett album (länk) på hemsidan körs den dynamiska routern igång med id:t som blir själva siffran. Med routern Get visar man slim filen "/albums/show". Sen ville jag kalla på en slim-fil i en mapp och för att göra detta behövde jag använda mig av symbolen : med själva länken för slim-filen inom dubbelfnuttar. Jag ville även att hemsidan skulle visa upp artisten för det album man klickar på. Enligt min databas har jag en albums tabell och artists tabell. Inom albums tabellen finns det AlbumId med främmande nyckel som håller också koll på artistId (vilken artist albumet hör till). Exempelvis ett album har artistId 8,dvs bandet har artistId 8. ArtistId (siffran 8 i detta fallet) kallas för främmande nyckel för att det är primär nyckel i artists tabellen. 
 
v.12
Visa album, visa artist
v.13
lägg till och ta bort album
v.15
Uppdatera album och inloggningsystem
v.16
Färdigställa min kod och utföra yardoc. Titta igenom databasen, koden, ER-diagramen och sammanställa slutuppgiften som helhet.