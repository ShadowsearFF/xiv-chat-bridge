<img src="images/icon.png" width="96" alt="">

# XIV Chat

[English](README.md)

XIV Chat porta su iPhone e iPad la chat di Final Fantasy XIV, insieme a hotbar, mappa, gruppo e Duty. Un plugin di Dalamud sul PC collega il gioco all'app.

> [!WARNING]
> Dalamud e i plugin di terze parti violano i termini di servizio di Square Enix. Li usi a tuo rischio.

## Scarica

**Plugin:** aggiungi questo indirizzo in Dalamud, poi [segui i passi](#installa-il-plugin).

```
https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
```

**App:** per prima cosa installa [TestFlight](https://apps.apple.com/it/app/testflight/id899247664), l'app di Apple per le versioni di prova. Poi apri l'[invito a XIV Chat](https://testflight.apple.com/join/6PNJYecK) dall'iPhone o dall'iPad.

<p>
  <img src="images/wide.png" width="100%" alt="Chat con gruppo e mappa accanto, su iPhone Duo aperto">
</p>
<p>
  <img src="images/controller.png" width="24%" alt="Controller con cross hotbar, levette e pulsanti del bersaglio">
  <img src="images/duty.png" width="24%" alt="Duty Finder con una roulette in coda">
  <img src="images/party-finder.png" width="24%" alt="Annunci del Party Finder con i ruoli liberi">
  <img src="images/map.png" width="24%" alt="Mappa con la griglia delle coordinate">
</p>

## Cosa puoi fare

**Chat**
- Leggi e rispondi in tutti i canali, o mostra solo quelli che vuoi.
- Traduci i messaggi, o la tua risposta, direttamente sul dispositivo.
- Tocca un nome per mandare un Tell, invitare o silenziare.
- Tocca un oggetto linkato per vedere i prezzi del mercato.

**Avvisi**
- Ricevi Tell, menzioni, Duty pronti, ready check e inviti anche con l'app in background.
- Segui la coda sulla schermata di blocco e nella Dynamic Island.
- Scopri quando tornano i Retainers.

**Missioni**
- Iscriviti a una Roulette o fino a cinque Duty, con opzioni come Unrestricted Party.
- Sfoglia il Party Finder, unisciti a un gruppo o linkalo in chat.
- Controlla reset, valute e membri della Free Company online nel Diario.

**Persone e mappa**
- Segui HP e MP del gruppo e tocca un membro per prenderlo di mira.
- Vedi quali amici sono online e dove si trovano.
- Segui la tua posizione su una griglia e tocca un punto per leggerne le coordinate.
- Sfoglia tutte le mappe e manda un segnalino in chat.
- Tieni mappa e gruppo accanto alla chat su iPad e iPhone Duo aperto.

**Controller**
- Usa hotbar, cross hotbar, Quick Panel, macro ed emote.
- Muovi personaggio e telecamera, scegli i bersagli e salta.
- Passa dalla modalità gamepad a quella mouse e tastiera nel gioco.
- Usa il trackpad per il cursore, con la finestra del gioco in primo piano.
- Fai Logout o chiudi il gioco.

L'app ha cinque temi scuri ed è in italiano e inglese.

Non hai il PC vicino? In **Impostazioni** tocca **Prova senza PC** per esplorarla con giocatori inventati.

## Cosa serve

- Un PC Windows con il gioco avviato da XIVLauncher e Dalamud attivo.
- Un iPhone o iPad con iOS 27 o successivo.

## Installa il plugin

1. Nel gioco scrivi `/xlsettings` e apri **Experimental**.
2. In **Custom Plugin Repositories** incolla questo indirizzo, premi **+** e salva:

   ```
   https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
   ```

3. Scrivi `/xlplugins`, apri **Tutti i Plugin**, cerca **XIV Chat Bridge** e installalo.
4. Se Windows chiede l'accesso alla rete, consenti solo le reti private.

Preferisci il file? [Scarica il plugin](plugin/XIVChatBridge-0.9.10.2.zip). Installato a mano, non si aggiorna da solo.

## Collega l'app

App e plugin devono essere entrambi alla versione 0.9.2 o successiva.

1. Tieni telefono e PC sulla stessa rete Wi-Fi.
2. Nel gioco scrivi `/xivchat` e copia il token.
3. Nelle impostazioni dell'app scegli il PC, inserisci il token e tocca **Connetti**.

## Aggiornamenti

Dalamud trova da solo le nuove versioni. Per installarle in automatico:

1. Apri le impostazioni degli aggiornamenti automatici in `/xlsettings`.
2. Scegli **Auto-update main repository plugins**.
3. In **Per-plugin overrides** aggiungi XIV Chat Bridge e scegli **Always update this**.

Arrivi da una versione precedente? La 0.9.2 crea un token nuovo: copialo una volta da `/xivchat` nell'app.

## Privacy e sicurezza

- La chat passa direttamente dal PC al tuo dispositivo, senza server in mezzo.
- L'app contatta il Lodestone per i ritratti e Universalis per i prezzi.
- Senza il tuo token nessuno si collega. Puoi cambiarlo in `/xivchat`.
- Il collegamento è cifrato e il token non viene mai trasmesso.
- Fuori casa usa una VPN come [Tailscale](https://tailscale.com).
- Non aprire mai la porta del plugin sul router.
- Il controllo dal telefono parte attivo. Puoi spegnerlo in `/xivchat`.

## Problemi?

[Apri una segnalazione](https://github.com/ShadowsearFF/xiv-chat-bridge/issues) e racconta cosa è successo. Non pubblicare mai il token.

<sub>Progetto non ufficiale, non affiliato a Square Enix. FINAL FANTASY è un marchio di Square Enix Holdings Co., Ltd. [Licenze di terze parti](THIRD-PARTY-NOTICES.txt)</sub>
