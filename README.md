HJEM / OPPUSSING
1. Åpne index.html i nettleseren for lokal bruk. Data lagres i nettleseren, ikke på tvers av enheter. Ikke registrer reelle kjøp før felles modus er satt opp; lokal data overføres ikke automatisk.
2. Opprett et prosjekt på supabase.com. Under Authentication > Users oppretter du to bekreftede brukere med passord. Deaktiver offentlig registrering i Auth-innstillingene. Bruk unike passord.
3. Erstatt alle forekomster av PERSON1@example.com og PERSON2@example.com i setup.sql med de nøyaktige e-postadressene. Kjør SQL én gang i SQL Editor.
4. Publiser index.html på en statisk HTTPS-vert, eksempelvis GitHub Pages (kun appfilen, ikke SQL med e-postadresser).
5. På hvert apparat åpner dere nettadressen, velger Innstillinger og fyller inn prosjektets URL og publishable key (aldri secret/service_role). Koble til og logg inn med egen bruker.
6. Test at begge kan lese og lagre, at en tredje bruker ikke kan lese, og at kvitteringer ikke er offentlige. Bruk Synkroniser ved behov. Samtidige endringer avvises ved konflikt; prøv igjen. Enhetsdata synkroniseres ved innlogging, manuell oppdatering og lagring, ikke kontinuerlig.
7. Last ned data-backup regelmessig. JSON-backup inneholder kjøpsdata, men ikke selve skybaserte kvitteringsfilene. Sletting av kjøp sletter ikke opplastet skyfil; administrer disse i Storage.
Ikke live-testet mot Supabase. Lokal lagring har begrenset plass, særlig for bilder. Ingen Office-lisens nødvendig. Gratisplaner kan ha begrensninger.
