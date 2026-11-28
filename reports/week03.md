3.8 

1. Prometheuksella näkee yhteenvedon kaikesta valvottavasta samaan aikaan, ilman että tarvitsee suorittaa yksittäisiä komentoja
2. Ylläpitäjän kannattaa seurata vähintään levytilaa, CPU ja muistin kuormitusta, sekä verkkoliikenteen määrää.
3. Dashboardista pystyy seuraamaan palvelimen kuntoa, kuormitusta, tallennustilaa ja päällä oloa.
4. Lisäisin "uptime" seurannan.
5. Monitorointitiedot antavat hyvät lähtökohdat vianselvitykseen.

Raportointi.

Prometheus monitorointi hakee jatkuvasti tietoja palvelimilta, joille on asennettu node exporter.
Node exporter vastaa suuren määrän tietoja, joista voidaan rakentaa dashboard palvelimen valvomiseen.
Käyttöönottoa varten asennetaan, puretaan ja käynnistetään node exporter, jonka jälkeen tarkistetaan että se vastaa curl komentoon.
Tuloksena pitäisi näkyä suuri määrä tietoja.
/home/omistaja/Verkonhallinta/reports/images/Screenshot 2026-11-28 085015.png
Avataan Prometheus selaimessa ja tarkistetaan, että palvelin vastaa.
Kirjaudutaan Grafanaan ja lisätään tietolähteeksi Prometeus, jonka jälkeen voidaan luoda haluttu dashboard.

Prometeuksen targets sivulta nähdään tila (up tai down), milloin viimeksi on kyselty tietoja, hostname, ja endpoint.
/home/omistaja/Verkonhallinta/reports/images/Screenshot 2026-11-28 085356.png

Dashboard:
/home/omistaja/Verkonhallinta/reports/images/Screenshot 2026-11-28 090807.png

Levyn kuormittamistesti nostaa levyn käyttöä näkyvästi kuudesta prosentista kahdeksaan, mutta cpu:n kuormitus ei nosta huomattavasti. Verkkoliikenne nousee nollasta, 2500:aan bittiin, mutta putoaa nopeasti takaisin.

SNMP:n ja Prometheuksen suurin ero on niiden käyttötarkoituksessa. SNMP keskittyy pääasiassa verkkolaitteiden, kuten reitittimien ja kytkimien, valvontaan. Prometheus puolestaan soveltuu paremmin palvelimien, sovellusten ja pilviympäristöjen seurantaan. SNMP on yleensä helpompi ottaa käyttöön, kun taas Prometheus tarjoaa monipuolisemmat mittarit, visualisoinnin Grafanan avulla sekä hälytysmahdollisuudet.



Harjoituksessa opin, että SNMP:llä ja Prometheuksella on vähän erilainen tarkoitus. SNMP keskittyy enemmän verkkolaitteiden valvontaan, kun taas Prometheus mahdollistaa huomattavasti laajemman palvelimien ja järjestelmien seurannan.
