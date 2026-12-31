<img src="images/icon.png" width="96" alt="">

# XIV Chat

[Italiano](README.it.md)

XIV Chat brings your Final Fantasy XIV chat to iPhone and iPad, along with your party, fights, duties, map and hotbars. A Dalamud plugin on your PC connects the game to the app.

> [!WARNING]
> Dalamud and third-party plugins break Square Enix's Terms of Service. Use them at your own risk.

## Get it

**Plugin:** add this address in Dalamud, then [follow the steps](#install-the-plugin).

```
https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
```

**App:** first, install [TestFlight](https://apps.apple.com/app/testflight/id899247664), Apple's app for test versions. Then open the [XIV Chat invite](https://testflight.apple.com/join/6PNJYecK) on your iPhone or iPad.

<p>
  <img src="images/wide.png" width="100%" alt="Chat with the party and the map next to it, on an open iPhone Duo">
</p>
<p>
  <img src="images/dashboard.png" width="23%" alt="Dashboard with chat, party and battle tiles">
  <img src="images/battle.png" width="23%" alt="Damage per second for you and your party">
  <img src="images/controller.png" width="23%" alt="Controller with cross hotbar, sticks and target buttons">
  <img src="images/party-finder.png" width="23%" alt="Party Finder listings with open roles">
</p>

## What you can do

**Home**
- Build your Dashboard with up to four tiles. Choose from twenty, such as chat, Party Finder or free bag space.
- Keep chat, party and friends one tap away.

**Chat**
- Read and answer every channel, and show only the ones you want.
- Follow Tells as separate conversations, one per person.
- Search your messages, and answer faster with Quick Replies.
- Translate messages, or your own reply, right on your device.
- Tap a name to send a Tell, invite or mute a player.

**Battle**
- See your party's damage, healing and damage taken during the fight.
- Open a player to see skills, targets, effects and deaths.
- Go back to past fights by duty, add notes and compare attempts.
- Review each pull on its own, or open **Whole Instance** in **History** to add them up. Boss fights have a crown.
- Choose **Bosses Only** to leave out trash mobs.
- Follow your own progress in each duty.
- Export a fight as an image or a spreadsheet, with other players' names hidden if you like.

Battle starts switched off and needs another plugin: [set up IINACT](#set-up-iinact).

**Alerts**
- Get Tells, mentions, duty pops, ready checks and party invites while the app is in the background.
- Choose words that send you an alert when someone writes them.
- Know when a friend logs in, a Retainer is back or the weekly reset arrives.
- Follow your queue on the Lock Screen and in the Dynamic Island.

Silent audio keeps the app connected in the background. To stop it, turn off **Stay Connected in Background**.

**Adventure**
- Queue for a roulette or up to five duties, with options such as Unrestricted Party.
- Browse the Party Finder, join a party or link it in chat.
- In the **Journal**, tick off daily and weekly activities, and see the time left until each reset.
- In **Items**, search your bags, Armoury Chest, saddlebag and Retainers.
- Follow an item to check its market prices. Get an alert when it drops below your limit.
- Put your queue, Retainers and resets on the Home Screen with a widget.

**People and map**
- Watch your party's HP and MP, and tap a member to target them.
- See which friends and Free Company members are online, also from the Dashboard.
- Follow your position on a coordinate grid, and touch any point to read its coordinates.
- Browse every map and send a flag to chat.
- Keep the map and your party next to the chat on iPad and an open iPhone Duo.

**Controller**
- Use hotbars, cross hotbars, the Quick Panel, macros and emotes.
- Move your character and camera, pick targets and jump.
- Switch the game between gamepad mode and mouse and keyboard mode.
- Use the trackpad for the game's cursor, with the game window in front.
- Log out or close the game.

**Appearance**
- Pick one of ten city themes, from Limsa Lominsa to Solution Nine, or five plain colors.
- Turn animations off whenever you like.

<p>
  <img src="images/theme-limsa-lominsa.png" width="23%" alt="Limsa Lominsa theme">
  <img src="images/theme-gridania.png" width="23%" alt="Gridania theme">
  <img src="images/theme-kugane.png" width="23%" alt="Kugane theme">
  <img src="images/theme-crystarium.png" width="23%" alt="Crystarium theme">
</p>

The app works in English and Italian.

No PC nearby? Open **Settings** and tap **Try Without a PC** to explore with made-up players.

## Coming in version 0.9.14

The new plugin is already here. The new app comes with Apple's approval: until then, the invite installs version 0.9.10.

- **Compare players:** see up to four players from one fight side by side, or two of your own attempts.
- **Training:** build a rotation for your job, or record it from the game on a striking dummy. Recording leaves out skills that only move you. Then follow it live and see how closely you matched it. XIV Chat never presses a skill for you.
- **Positionals:** after a fight, the Battle summary shows the ones you hit and missed. It covers your character only.
- **Dashboard:** touch and hold a tile to move, resize or remove it, or add the new Training tile. iPhone, iPhone Duo and iPad each keep their own layout.
- **Characters:** chat, fights and progress stay separate for each character.
- **iCloud:** share your preferences and rotations across your devices. It's off until you turn it on, and you choose whether to add your battle history.
- **Tabs:** Training gets its own, and the map moves to Adventure. Show or hide Battle, Training and Controller during setup or in Settings.
- **Controller:** the Controls tab has hotbars, sticks and targets together. It replaces Hotbar and Move.

<p>
  <img src="images/positionals.png" width="23%" alt="Battle summary with positionals hit and missed">
  <img src="images/record-rotation.png" width="23%" alt="Recording a rotation skill by skill">
  <img src="images/controls.png" width="23%" alt="Controller with the new Controls tab">
  <img src="images/dashboard-edit.png" width="23%" alt="Dashboard being edited, with the Training tile">
</p>

## What you need

- A Windows PC running the game through XIVLauncher, with Dalamud on.
- An iPhone with iOS 27 or an iPad with iPadOS 27, or later.
- App version 0.9.10 and plugin version 0.9.10.7, or later.

## Install the plugin

1. In game, type `/xlsettings` and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste this address, press **+** and save:

   ```
   https://raw.githubusercontent.com/ShadowsearFF/xiv-chat-bridge/main/repo.json
   ```

3. Type `/xlplugins`, open **All Plugins**, search for **XIV Chat Bridge** and install it.
4. If Windows asks about network access, allow private networks only.

Prefer a file? [Download the plugin](plugin/XIVChatBridge-0.9.14.1.zip). Installed by hand, it won't update itself.

## Connect the app

1. Connect your iPhone or iPad to the same network as your PC.
2. In game, type `/xivchat` and copy the token.
3. In the app's settings, pick your PC, enter the token and tap **Connect**.

## Set up IINACT

[IINACT](https://github.com/marzent/IINACT) is a separate plugin by marzent. It works out the damage and healing you see in Battle. Training needs it too.

1. In game, type `/xlsettings` and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste this address, press **+** and save:

   ```
   https://raw.githubusercontent.com/marzent/IINACT/main/repo.json
   ```

3. Type `/xlplugins`, search for **IINACT** and install it.
4. Type `/iinact`. The **Status** tab should say **Listening on**.
5. In the app, open **Battle** and tap **Turn On**.

XIV Chat Bridge finds IINACT by itself. The numbers appear when your character joins a fight.

**Reading the numbers**
- Damage over time and shields are estimates. Healing includes overhealing.
- Limit Breaks are marked among the caster's skills. They don't count toward damage per second or damage percentages.
- Actions a duty gives you, such as magitek attacks, don't count toward your damage. This needs plugin version 0.9.14.1.
- **Instance Length** is the whole duty. **Time in Combat** is only the fighting, and damage per second is based on it.
- In older duties, some bosses may not be recognized.
- In a cross-world party outside a duty, you only see your own character.

**The log on your PC**

IINACT saves a log in `Documents\IINACT`, and it includes your chat. XIV Chat doesn't need it. To change this, type `/iinact` and open **Parser**:
- To stop the log, turn off **Write out network log file**.
- To leave out only the chat, turn off **Include chat and echo messages in log files**.

**Credits**

Battle exists thanks to [IINACT](https://github.com/marzent/IINACT) by marzent. IINACT builds on [FFXIV_ACT_Plugin](https://github.com/ravahn/FFXIV_ACT_Plugin) by ravahn and [OverlayPlugin](https://github.com/OverlayPlugin/OverlayPlugin) by RainbowMage, hibiyasleep and ngld. These projects are independent and not affiliated with XIV Chat.

## Updates

Dalamud finds new versions on its own. To install them automatically:

1. Open the auto-update settings in `/xlsettings`.
2. Choose **Auto-update main repository plugins**.
3. Under **Per-plugin overrides**, add XIV Chat Bridge and pick **Always update this**.

Updating from a version before 0.9.2? Your token changes: copy the new one from `/xivchat` into the app.

## Privacy and safety

- Chat goes straight from your PC to your device, with no server in between.
- The app contacts the Lodestone for portraits and Universalis for item prices.
- The app keeps your data on your device. If you back up your device to iCloud, the backup includes your saved chat.
- From app version 0.9.14, you can turn on iCloud sync. Your preferences, rotations, lists and alert words then go to your private iCloud space.
- Battle history includes other players' names, so it goes to iCloud only if you choose to add it.
- iCloud sync leaves out your chat, token and training attempts.
- To remove synced data, open **iCloud** in Settings and tap **Delete Data from iCloud**.
- Nobody can connect without your token. You can replace it in `/xivchat`.
- The connection is encrypted, and your token is never sent over it.
- Away from home, use a VPN such as [Tailscale](https://tailscale.com).
- Never open the plugin's port on your router.
- Phone control starts switched on. You can turn it off in `/xivchat`.

## Problems?

[Open an issue](https://github.com/ShadowsearFF/xiv-chat-bridge/issues) and say what happened. Never post your token.

<sub>Unofficial project, not affiliated with Square Enix. FINAL FANTASY is a trademark of Square Enix Holdings Co., Ltd. [Third-party licenses](THIRD-PARTY-NOTICES.txt)</sub>
