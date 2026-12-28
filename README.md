<img src="images/icon.png" width="96" alt="">

# XIV Chat

[Italiano](README.it.md)

XIV Chat brings your Final Fantasy XIV chat to iPhone and iPad, along with your hotbars, map, party and duties. A Dalamud plugin on your PC connects the game to the app.

> [!WARNING]
> Dalamud and third-party plugins break Square Enix's Terms of Service. Use them at your own risk.

## Get it

**Plugin:** add this address in Dalamud, then [follow the steps](#install-the-plugin).

```
https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
```

**App:** first, install [TestFlight](https://apps.apple.com/app/testflight/id899247664), Apple's app for test versions. XIV Chat's public test isn't open yet: the invite link will appear here.

<p>
  <img src="images/wide.png" width="100%" alt="Chat with the party and the map next to it, on an open iPhone Duo">
</p>
<p>
  <img src="images/controller.png" width="24%" alt="Controller with cross hotbar, sticks and target buttons">
  <img src="images/duty.png" width="24%" alt="Duty Finder with a roulette in the queue">
  <img src="images/party-finder.png" width="24%" alt="Party Finder listings with open roles">
  <img src="images/map.png" width="24%" alt="Map with the coordinate grid">
</p>

## What you can do

**Chat**
- Read and answer every channel, and show only the ones you want.
- Translate messages, or your own reply, right on your device.
- Tap a name to send a tell, invite or mute a player.
- Tap a linked item to see its market prices.

**Alerts**
- Get tells, mentions, duty pops, ready checks and party invites while the app is in the background.
- Follow your queue on the Lock Screen and in the Dynamic Island.
- Know when your Retainers are back.

**Duties**
- Queue for a roulette or up to five duties, with options such as Unrestricted Party.
- Browse the Party Finder, join a party or link it in chat.
- Check resets, currencies and Free Company members online in the Journal.

**People and map**
- Watch your party's HP and MP, and tap a member to target them.
- See which friends are online and where they are.
- Follow your position on a coordinate grid, and touch any point to read its coordinates.
- Browse every map and send a flag to chat.
- Keep the map and your party next to the chat on iPad and an open iPhone Duo.

**Controller**
- Use hotbars, cross hotbars, the Quick Panel, macros and emotes.
- Move your character and camera, pick targets and jump.
- Switch the game between gamepad and mouse mode.
- Use the trackpad for the game's cursor, with the game window in front.
- Log out or close the game.

The app has five dark themes and works in English and Italian. The plugin's own window is in Italian for now.

No PC nearby? Open **Settings** and tap **Try Without a PC** to explore with made-up players.

## What you need

- A Windows PC running the game through XIVLauncher, with Dalamud on.
- An iPhone or iPad with iOS 27 or later.

## Install the plugin

1. In game, type `/xlsettings` and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste this address, press **+** and save:

   ```
   https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
   ```

3. Type `/xlplugins`, open **All Plugins**, search for **XIV Chat Bridge** and install it.
4. If Windows asks about network access, allow private networks only.

Prefer a file? [Download the plugin](plugin/XIVChatBridge-0.9.2.zip). Installed by hand, it won't update itself.

## Connect the app

The app and the plugin both need version 0.9.2 or later.

1. Put your phone and PC on the same Wi-Fi.
2. In game, type `/xivchat` and copy the token.
3. In the app's settings, pick your PC, enter the token and tap **Connect**.

## Updates

Dalamud finds new versions on its own. To install them automatically:

1. Open the auto-update settings in `/xlsettings`.
2. Choose **Auto-update main repository plugins**.
3. Under **Per-plugin overrides**, add XIV Chat Bridge and pick **Always update this**.

Coming from an earlier version? Version 0.9.2 creates a new token: copy it from `/xivchat` into the app once.

## Privacy and safety

- Chat goes straight from your PC to your device, with no server in between.
- The app contacts the Lodestone for portraits and Universalis for item prices.
- Nobody can connect without your token. You can replace it in `/xivchat`.
- The connection is encrypted, and your token is never sent over it.
- Away from home, use a VPN such as [Tailscale](https://tailscale.com).
- Never open the plugin's port on your router.
- Phone control starts switched on. You can turn it off in `/xivchat`.

## Problems?

[Open an issue](https://github.com/ShadowsearFF/xiv-chat-bridge/issues) and say what happened. Never post your token.

<sub>Unofficial project, not affiliated with Square Enix. FINAL FANTASY is a trademark of Square Enix Holdings Co., Ltd. [Third-party licenses](THIRD-PARTY-NOTICES.txt)</sub>
