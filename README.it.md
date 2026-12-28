<img src="images/icon.png" width="96" alt="">

# XIV Chat

[English](README.md)

Leggi e scrivi nella chat di Final Fantasy XIV da iPhone e iPad.

> [!WARNING]
> Dalamud e i plugin di terze parti violano i termini di servizio di Square Enix. Li usi a tuo rischio.

<p>
  <img src="images/chat.png" width="32%" alt="Chat filtrata per Party, FC e Tell">
  <img src="images/controller.png" width="32%" alt="Controller con hotbar, levette e pulsanti del bersaglio">
  <img src="images/duty.png" width="32%" alt="Duty Finder con una roulette in coda">
</p>

## Cosa fa

- **Chat:** segui tutti i canali, rispondi e traduci i messaggi sul dispositivo.
- **Avvisi:** ricevi Tell, Duty pronti e Retainer tornati, anche con l'app in background.
- **Duty Finder e Party Finder:** sfoglia, iscriviti e unisciti ai gruppi.
- **Controller:** usa hotbar, macro ed emote, o muovi il personaggio.
- **Mappa, amici e gruppo:** li controlli senza tornare al PC.

## Cosa serve

- Un PC Windows con il gioco avviato da XIVLauncher e Dalamud attivo.
- Un iPhone o iPad con iOS 27 o successivo.
- L'app XIV Chat. Il TestFlight pubblico non è ancora aperto: il link comparirà qui.

## Installa il plugin

1. Nel gioco scrivi `/xlsettings` e apri **Experimental**.
2. In **Custom Plugin Repositories** incolla questo indirizzo, premi **+** e salva:

   ```
   https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
   ```

3. Scrivi `/xlplugins`, cerca **XIV Chat Bridge** e installalo.
4. Se Windows chiede l'accesso alla rete, consenti solo le reti private.

Preferisci il file? [Scarica il plugin](plugin/XIVChatBridge-0.9.0.zip). Installato a mano, non si aggiorna da solo.

## Collega l'app

1. Tieni telefono e PC sulla stessa rete Wi-Fi.
2. Nel gioco scrivi `/xivchat` e copia il token.
3. Nelle impostazioni dell'app scegli il PC, inserisci il token e tocca **Connetti**.

## Aggiornamenti

Dalamud trova da solo le nuove versioni. Per installarle in automatico:

1. Apri le impostazioni degli aggiornamenti automatici in `/xlsettings`.
2. Scegli **Auto-update main repository plugins**.
3. In **Per-plugin overrides** aggiungi XIV Chat Bridge e scegli **Always update this**.

## Privacy e sicurezza

- La chat passa direttamente dal PC al tuo dispositivo, senza server in mezzo.
- L'app contatta il Lodestone per i ritratti e Universalis per i prezzi.
- Senza il tuo token nessuno si collega. Puoi cambiarlo in `/xivchat`.
- Il collegamento non è cifrato. Fuori casa usa una VPN come [Tailscale](https://tailscale.com).
- Non aprire mai la porta del plugin sul router.
- Il controllo dal telefono parte attivo. Puoi spegnerlo in `/xivchat`.

## Problemi?

[Apri una segnalazione](https://github.com/ShadowsearFF/xiv-chat-bridge/issues) e racconta cosa è successo. Non pubblicare mai il token.

<sub>Progetto non ufficiale, non affiliato a Square Enix. FINAL FANTASY è un marchio di Square Enix Holdings Co., Ltd. [Licenze di terze parti](THIRD-PARTY-NOTICES.txt)</sub>
