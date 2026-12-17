# Tuut-dienstregeling

Maakt een paar keer per dag van de landelijke ov-dienstregeling een kleine versie met alleen bussen, voor de Android-app Tuut.
De bestanden staan bij [Releases](../../releases/tag/actueel).

Bron: [OVapi](https://gtfs.ovapi.nl/nl/), `gtfs-nl.zip`. `omzetter.jar` doet het omzetten.

Daarnaast leert de taak *Vertraging leren* (`leren.yml`) hoe lang bussen echt over elk stuk tussen twee haltes doen. Op werkdagen vier keer en in het weekend twee keer per dag haalt hij een uur lang elke 5 minuten `tripUpdates.pb` op. Per stuk en dagdeel houdt hij bij hoeveel seconden bussen uitlopen of inlopen (`leren-staat.gz`), en hij toetst of de verwachtingen van OVapi daarmee beter worden. Pas als dat zo is, komen de correcties in `vertraging-1.gz` voor de app; anders is dat bestand leeg. In `leren.txt` staat per keer wat er gemeten is.

GitHub zet geplande taken uit als hier 60 dagen niets verandert. Aanzetten kan onder Actions.
