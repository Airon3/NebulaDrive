# Privacy di Mizar Auto

Aggiornata al 30 dicembre 2026. Mizar Auto (prima NebulaDrive) è un progetto personale, senza pubblicità e senza statistiche d'uso.

## Senza account
Impostazioni, impegni, indirizzi e conversazioni restano sul telefono.

## Con l'account (facoltativo)
Servono a ritrovare il profilo su un altro dispositivo e sono conservati con Firebase, un servizio di Google:
- l'email e i dati tecnici dell'accesso. La password la gestisce Firebase: chi sviluppa l'app non può leggerla;
- il profilo: nome, città, indirizzi di casa e lavoro, impegni scritti dentro Mizar Auto, routine e aspetto dell'app;
- le tue chiavi personali di Claude e, se la usi, di ElevenLabs, per ritrovarle su un altro telefono. Puoi evitarlo spegnendo **Chiavi nel mio account** in Setup, Account.

Attraverso l'app ognuno vede solo i propri dati. Chi amministra il progetto Firebase può però tecnicamente accedervi, chiavi comprese: usa chiavi create apposta per questa app, con un limite di spesa. Puoi annullarle in ogni momento su platform.claude.com ed elevenlabs.io.

## Cosa resta sempre e solo sul telefono
Le conversazioni, la rubrica e la chiave della voce Google (cifrata). Anche le chiavi di Claude ed ElevenLabs, se non hai un account o se scegli di non salvarle online.

## Servizi contattati dall'app
- **"Ehi Mizar"** viene riconosciuto sul telefono, solo con l'app visibile: quell'audio non viene salvato né inviato. Se registri la tua chiamata, sul telefono resta solo un'impronta numerica della frase, mai l'audio: la cancelli con Ricomincia o uscendo dall'account. Si spegne da Setup, Voce.
- **Riconoscimento vocale del telefono**, di solito quello di Google: riceve l'audio mentre parli con Mizar.
- **Anthropic (Claude)**, solo per le domande libere e con la tua chiave: riceve la domanda, gli ultimi messaggi, nome, città in cui ti trovi (o quella del profilo), data, meteo, impegni, stato della musica e batteria.
- **ElevenLabs** o **Google Text-to-Speech**, solo se attivi una delle loro voci con la tua chiave: ricevono il testo da leggere.
- **Calendario del telefono** (facoltativo): l'app legge i prossimi impegni per mostrarli e leggerteli. Non li modifica, non li salva nell'account e li manda solo a Claude quando fai una domanda libera. Quelli nuovi li salvi tu nell'app di calendario che hai scelto.
- **Posizione approssimativa** (facoltativa): solo con l'app aperta, per il meteo di dove sei. Non viene salvata né messa nell'account. Si spegne da Setup, Conducente.
- **Open-Meteo**: riceve la città oppure la posizione approssimativa. Il nome del posto lo trova il servizio di Android, di solito di Google.
- **GitHub**: per cercare le versioni nuove.
- **Spotify**: per scaricare la copertina del brano che stai ascoltando.
- **Le app di navigazione, musica e telefono che scegli**: ricevono la destinazione, il brano o il numero quando le apri da Mizar Auto.

## App dentro i widget (facoltativo, spento di base)
Con Shizuku l'app può aprire la mappa e la musica in un riquadro e inoltrare i tuoi tocchi. Può anche regolare il volume della musica. Non legge e non salva ciò che mostrano.

## Eliminare i dati
Setup, Account, **Elimina account** cancella subito l'account, il profilo e le chiavi salvati online. Per togliere i dati dal telefono disinstalla l'app.

## Contatti
Per domande o richieste sui tuoi dati apri una segnalazione nella pagina GitHub di questo progetto, senza scriverci dati personali: è pubblica.
