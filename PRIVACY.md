# Privacy di NebulaDrive

Aggiornata al 29 dicembre 2026. NebulaDrive è un progetto personale, senza pubblicità e senza statistiche d'uso.

## Senza account
Impostazioni, impegni, indirizzi e conversazioni restano sul telefono.

## Con l'account (facoltativo)
Servono a ritrovare il profilo su un altro dispositivo e sono conservati con Firebase, un servizio di Google:
- l'email e i dati tecnici dell'accesso. La password la gestisce Firebase: chi sviluppa l'app non può leggerla;
- il profilo: nome, città, indirizzi di casa e lavoro, impegni, routine e aspetto dell'app;
- la tua chiave personale di Claude, per ritrovarla su un altro telefono. Puoi evitarlo spegnendo **Chiave nel mio account** in Setup, Account.

Attraverso l'app ognuno vede solo i propri dati. Chi amministra il progetto Firebase può però tecnicamente accedervi, chiave di Claude compresa: usa una chiave creata apposta per NebulaDrive, con un limite di spesa. Puoi annullarla in ogni momento su platform.claude.com.

## Cosa resta sempre e solo sul telefono
Le conversazioni, la rubrica e la chiave della voce Google (cifrata). Anche la chiave di Claude, se non hai un account o se scegli di non salvarla online.

## Servizi contattati dall'app
- **Riconoscimento vocale del telefono**, di solito quello di Google: riceve l'audio mentre parli con Jarvis.
- **Anthropic (Claude)**, solo per le domande libere e con la tua chiave: riceve la domanda, gli ultimi messaggi, nome, città, data, meteo, impegni, stato della musica e batteria.
- **Google Text-to-Speech**, solo se attivi la voce naturale: riceve il testo da leggere.
- **Open-Meteo**: riceve la città.
- **GitHub**: per cercare le versioni nuove.
- **Google Maps, Waze e Spotify**: ricevono la destinazione o il brano quando li apri dall'app.

## Eliminare i dati
Setup, Account, **Elimina account** cancella subito l'account, il profilo e la chiave salvati online. Per togliere i dati dal telefono disinstalla l'app.

## Contatti
Per domande o richieste sui tuoi dati apri una segnalazione nella pagina GitHub di questo progetto, senza scriverci dati personali: è pubblica.
