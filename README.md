# DayAura

Je eigen kalender, in de stijl van TimeAura en FinAura: één bestand (`index.html`), werkt offline als app op je gsm (PWA), en je gegevens staan op je toestel en desgewenst in je eigen Google Drive.

## Wat zit erin

- **Vandaag**: je agenda (vandaag, morgen en overmorgen) groot in het midden; rechts de snelknoppen om te registreren, medicatie om af te vinken, je afspraken van vandaag en morgen uit Google Agenda.
- **Google Agenda**: afspraken bekijken, toevoegen, aanpassen en verwijderen vanuit DayAura (tik op een afspraak of op **+ Afspraak**). Je registraties komen nooit in je agenda.
- **Kalender**: op de computer een ruim maandoverzicht zoals Google Agenda (balken voor meerdaagse afspraken, "Nog …" als een dag vol is); maandoverzicht (met knoppen om agenda's, je registraties of de cyclus even te verbergen; versleep ze in je eigen volgorde) met menstruatie, verwachte menstruatie, vruchtbare dagen, eisprong, je registraties en Google-afspraken. Tik op een dag voor alle details en om iets toe te voegen.
- **Cyclus**: voorspellingen voor de volgende maanden, gemiddelde/kortste/langste cyclus, vorige cycli, temperatuurgrafiek, meest voorkomende symptomen.
- **Gewicht**: snel je gewicht invullen (ook voor eerdere dagen), grafiek met 7-daags gemiddelde en optioneel doelgewicht, periodes van 1 maand tot alles, verschil sinds 7/30 dagen, BMI als je je lengte invult, en een lijst van alle metingen.
- **Seks**: overzicht met laatste keer, deze week/maand, gemiddeld per week en langste pauze; grafiek per week/maand, een maandkalender met stipjes; waar, bescherming, fase in je cyclus, moment van de dag en extra's. Kies 3 maanden, 6 maanden, 1 jaar of alles.
- **Dagboek**: foto's en schermafbeeldingen toevoegen (knop, plakken met Ctrl+V, slepen; verkleind tot max. 1440 px breed); schrijven voor vandaag of een eerdere dag, zoeken in al je stukjes, per maand gegroepeerd met je stemming, menstruatie en sport van die dag erbij, een maandkalender en "een jaar geleden".
- **Sport**: registreer de soort (Fitness, Wandelen, Fietsen, Badminton, Hond wandelen of je eigen), duur, afstand en intensiteit. Overzicht met maandkalender, minuten per week/maand, per soort, en filters per sport en periode.
- **Medicatie**: medicijnen met tijdstippen (dagelijks of om de x dagen), "als nodig"-medicatie, therapietrouw over 30 dagen, geschiedenis.
- **Registraties**: menstruatie (spotting/licht/normaal/hevig), symptomen, stemming, seks (bescherming, waar, extra), masturbatie (ikzelf of partner), medicatie, temperatuur, dagboek, plus **eigen registraties** (afvinken, getal met eenheid, schaal 1–5, tekst).
- **Op de gsm**: onderaan Vandaag, Kalender, Gewicht, Seks en **Meer** (Medicatie, Cyclus, Dagboek, Sport, Instellingen).
- **Exporteren als PDF** (Instellingen): per onderdeel of alles samen, voor een gekozen periode, als net opgemaakt overzicht via het afdrukvenster (Opslaan als PDF).
- **Instellingen**: Google-koppeling (agenda kiezen, Drive-sync), standaard cycluswaarden, snelknoppen, pincode, licht/donker, back-up (JSON) en CSV-export.

### Hoe de voorspelling werkt

Bloedingsdagen die minder dan 3 dagen uit elkaar liggen vormen één menstruatie (spotting telt niet). De cycluslengte is het gemiddelde van je laatste 6 cycli tussen 15 en 60 dagen; zonder historiek gebruikt DayAura de waarden uit Instellingen (standaard 28/5). De eisprong wordt geschat op 14 dagen (luteale fase, instelbaar) voor de volgende menstruatie; vruchtbaar = 5 dagen ervoor tot 1 dag erna. Het is een schatting, geen anticonceptie.

## Google koppelen

DayAura heeft een eigen Google Cloud-project ("DayAura") met een eigen OAuth-client (Web application). De client-ID staat bovenaan `index.html` in `window.DAYAURA_GOOGLE_CLIENT_ID`.

In dat project:
- staan de **Google Drive API** en de **Google Calendar API** aan;
- vraagt het toestemmingsscherm `drive.appdata`, `calendar.readonly`, `calendar.events` en `userinfo.email`;
- staat de app in *Testing* met je eigen account als testgebruiker;
- is `https://elsjespers.github.io` toegevoegd als **Authorized JavaScript origin**.

Draait DayAura op een ander adres, voeg dat adres dan toe als JavaScript origin. Het Drive-bestand heet `dayaura.json` en staat in de verborgen app-map.

## Lokaal testen

```
python3 -m http.server 8000
```
en open http://localhost:8000 (voeg `http://localhost:8000` toe als JavaScript origin als je Google lokaal wil testen).
