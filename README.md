# Couch Fern for Fire TV

**Test build 0.1.28 · Demo only**

For Fire OS 6 or later on devices that support Android apps. This APK does not run on Vega OS.

## Install 0.1.28

1. Keep **Couch Fern (test)** and its data on the TV. From 0.1.27, try **Settings → Check for updates**. If the installed version stays the same, check free space first, then use **Downloader → Home → 9337910** for this upgrade. You can also use [app.apk](https://github.com/couchfern/couchfern-app/releases/latest/download/app.apk).
2. Check that Fire TV identifies **Couch Fern (test)**. Select **Install** or **Update**. Open Couch Fern from the apps list if there is no **Open** button.
3. If the **Users** screen shows only **+ Add user**, set up the first administrator yourself before handing over the remote. If you previously set up Kids mode, select **Parent** with your existing PIN or choose **Kids**.
4. Open the administrator profile, then **Settings → Check for updates**. Confirm version **0.1.28**. If you need to set up a service, you can choose **Try demo**.

## Gridiron football replays

1. Choose an administrator profile. From the setup screen you can choose **Try demo**. Select **Gridiron** in the sidebar below **Guide**. Kids and Guest profiles cannot open this section.
2. Choose **NFL**, **College** or **Super Bowls** across the top. Use **Teams** to look up a team by name or abbreviation. The search box also accepts matchups, seasons and weeks. **Home** in this row returns to the Gridiron catalog.
3. **With players** shows games with saved replay links. Switch to **All listings** to include games without a player. For those games, the page shows **No replay link yet** and offers a way back to the results.
4. Choose **Watch game** to start the full replay. **Watch condensed** opens the shorter edition when one is available. For a game split into multiple files, Couch Fern checks that the parts are consecutive and come from the same source. It queues them under one **Watch game** button. The files stay separate, so you may see a brief loading screen between parts. If Couch Fern cannot confirm the order, it labels the replay **Incomplete** and offers **Watch clip**.
5. If the picture stalls or a link fails, press **Back** and choose **Try another source**. The **Next** label shows which server will open. Each press tries the next source for the same edition. A full game stays a full game. On a confirmed Byse 404 error, Couch Fern skips the missing link for this visit. Reopen the matchup to check it again later.

### Use the Fire TV remote

Playback and the next queued part start automatically when the provider supports it. If a player requires you to press its own Play button, use **Menu** to reach it.

| Button | What it does |
| --- | --- |
| **Select** or **Play/Pause** | Pause or resume playback. |
| **Up** or **Down** | Show the playback bar, like the one in Live TV. |
| **Left** or **Right** | Skip back or forward 10 seconds when the player supports seeking. |
| **Menu** | Switch to the provider’s controls. Use **Up** or **Down** to move and **Select** to activate a control. Press **Menu** again to return to Couch Fern’s controls. |
| Hold **Fast Forward** | If a part finishes without advancing, hold for about two seconds and release to start the next file. If you’re using the provider’s controls, press **Menu** first. |
| **Back** | Return to the matchup. Press **Back** again to return to your results. |

### How the replay catalog updates

The app includes a December 20, 2026 catalog of 6,843 listings. Of those, 1,492 have at least one replay link. The 3,895 choices include individual parts, different resolutions and alternate editions. They do not represent 3,895 separate games or a guarantee that each link plays. The APK contains no game videos.

With an administrator profile, Couch Fern checks for a new Gridiron catalog on GitHub about every 30 minutes while Home or Gridiron is open and playback is idle. The included catalog opens immediately. A successful refresh can add games or retire links without an app update. If **Catalog updated** appears, select **Gridiron** again to see the changes. **Gridiron checked** shows the time of the published catalog. **Saved catalog** means the app is using a previous copy.

If the feed is unavailable or more than four hours old, the TV can check a few public listing pages directly. Opening a game can also trigger a check for more replay links. Give the screen a few seconds to update. A full replay and a condensed edition have separate buttons. When a server offers two labeled resolutions, you can see both. Numbered alternatives without a stated resolution keep their original server number and show **(1)** or **(2)**.

The TV uses its internet connection to reach GitHub, public listing sites and replay providers. Those services can see its network address. No GitHub login, computer or TV service credentials are needed. Select a link marked **Provider page** to open the provider's own player. Only watch content you have permission to access.

The provider controls ads, playback quality, buffering and access. Avoid entering passwords or payment details into third-party players.

### Try a game with multiple servers

Open the December 17, 2026 San Francisco 49ers vs. Los Angeles Chargers matchup. Choose **Watch game**, then press **Back** and look at the **Next** label. Use **Try another source** to switch servers. The two files on Server 2 appear as one full-game option. **Watch condensed** stays separate. The available sources can change.

Installation, remote controls and playback still need confirmation on a physical Fire Stick.

## Check for skips and repeats on live and 24/7 channels

This build handles changes to the numbering and size of a live playlist when **Rewind live TV** is on. It can refresh a stalled download and wait briefly for a clip that the service lists before it is available. On services with compatible video quality choices, it can select a lighter stream when you tune in after slow downloads. Direct HLS playback can step down if the TV drops too many frames. The normal live delay setting stays the same.

1. Leave **Stream format** on **Automatic** and check whether **Rewind live TV** is on. Watch a live channel with a clock or ticker, then a 24/7 channel with familiar dialogue. Try ten minutes each.
2. Switch from preview to full screen on the same channel. Listen for a repeated phrase or missing dialogue. If it happens, note the approximate time, the rewind setting and whether you saw a spinner.
3. If a problem persists, finish any recordings before changing settings. Try the same channel again with rewind off. You can restore your previous setting afterward. Keep login details and playlist links private.

Local playback simulations passed the checks for changing playlist size, renumbered clips and late downloads. Physical Fire TV testing is still needed. If the source repeats the video itself, omits a clip or stops sending data longer than the available buffer, you may still see a jump or pause.

## Keep your saved login when reopening Couch Fern

In 0.1.20, leaving the app after your first sign-in could bring back the setup form even when the TV had saved your login. Version 0.1.21 checks the saved services when you return. It keeps your existing profiles and PIN choices. If the TV cannot read your services, wait 30 seconds and choose **Try again** on Home.

If you are still on 0.1.20 and the setup form appears unexpectedly, finish any recordings. Go to **Fire TV Settings → Applications → Manage Installed Applications → Couch Fern (test)**, choose **Force stop**, then **Launch application**. Check for the saved service before entering it again. Repeating setup can add a duplicate. Keep the app installed and leave its data intact.

This fix passed simulated tests with shared logins on two TVs, an unlocked administrator, locked and restricted profiles, and interrupted loading. A physical Fire TV test is still needed. Your provider still sets the rules for simultaneous streams.

## Move through a long channel list

- In **Guide**, press **Back** once from a channel or show to reach the group selector, such as **All channels**. Move right for **Earlier**, **Now**, **Later** or **Search**. Press **Down** to return to your spot. Press **Back** again from the controls to leave the grid.
- In **Live TV**, press **Back** from the channel list to reach its group. Press **Right** to return to the highlighted channel. Browsing leaves your current preview playing.
- In either list, hold **Select** on a channel to choose **Jump to top** or **Jump to channel**. Enter a channel number with the on-screen keypad. Jumps stay within the current list and respect profile restrictions. In Guide, **Go to current time** keeps the same channel.
- **Back** closes an open menu or keyboard first. From search results it clears the search. In full screen it closes player controls before returning to the previous view.

## Find something to watch on Home

Administrator profiles see a clock and a featured live show when listings are available. Select **Watch now** to start playback. Browsing Home does not start a stream. **Trending for you** uses repeat viewing on this profile over the past seven days. Identical rows share a single heading and a trending label.

Select a show in **Coming up next** for details, a reminder or a recording if supported. Reminders appear on this TV while Couch Fern is open on the same profile, about a minute before the show or at the start if you set one in the final minute. They do not wake the TV. Recordings still use local storage.

Kids and Guest profiles keep their approved channel lists. These changes have been tested with simulated remotes and sample listings. Physical Fire TV testing is still needed.

## Choose a server

Open **Server login**. Move right from **Server address** to **Servers**, then select **Wheels**. Couch Fern shows the name and moves to **Username**. You can select **Wheels** again to reopen the list and choose **Enter address manually**. Switching servers clears the unsaved login fields.

**Wheels uses HTTP.** Anyone who can read the network traffic could see a username and password sent to that server. The address can be read from the APK. No account, channels or subscription come with this shortcut. Use **Try demo** for playback testing.

**Set default** is optional. It remembers the server selection on this device. **Forget default** removes that preference and keeps saved accounts. These controls have passed simulated remote tests and still need a physical Fire TV test.

Home and Settings no longer show how many server connections are in use. Your service still controls its connection limit.

## Verify an in-app update

The version installed at the start of an update controls the installation. This build of Couch Fern sends the verified app directly to a Fire TV installation session. You still confirm the update on the TV. Check the installed version after reopening Couch Fern. Each TV updates separately.

If your TV reports a problem, keep the app installed. You can share the version and installer code without sharing account details. For a storage error, try freeing space by clearing other apps’ caches. If Fire TV gives no result, allow up to 90 seconds and recheck the installed version. The update from 0.1.27 to 0.1.28 still needs a physical Fire TV test.

## Manage temporary storage

Open an administrator profile and go to **Settings → Playback → Rewind live TV**. The row shows how much space recent live video uses and how much space is free when you open Settings.

- **On** keeps a short replay for pause, rewind and instant recording on supported channels. This build targets 64 MB across active streams, so the rewind window can be shorter. The newest three complete segments per stream and video being downloaded can temporarily take more space. A new rewind session needs at least 1 GB free.
- **Off** saves space when you next tune a channel. You lose live pause, rewind and instant recording in Live TV. You can still schedule supported shows from the Guide. Saved recordings remain on the TV.
- Couch Fern releases unused replay files when you leave and keeps files needed for active recordings. On startup, it removes interrupted update downloads and clears cached web resources when space is low.

If an update reports code 6, stop playback and finish any recordings. In Fire TV **Settings → Applications → Manage Installed Applications**, select the app and choose **Clear cache**. Check free space and retry the update. Avoid **Clear data** unless you intend to reset the app. It can erase saved services, users, PINs, favorites and local recordings.

## Find a live channel or a show airing now

- In **Live TV**, select **Search** directly below **All channels**.
- In **Guide**, select **Search** at the top right. Far down the grid, hold Select on a channel or show and choose **Search** from the menu.
- Use the remote to type a channel name, number or part of a current show’s title. The keyboard previews matches. Select **Search** to filter the channel list or Guide. Select a result to watch as usual.
- **Back** closes the keyboard without changing your previous search. **Clear** or **Back** from the results restores the channel list.

Search covers channels available for your user, including across channel groups. The search text stays on your device. For missing schedules, Couch Fern can request a limited guide download from your service. If listings are incomplete, you can still search channel names and numbers. Movies and Series remain separate for on-demand titles.

## Choose when to ask for a PIN

**Already have a profile?** Your existing lock stays in place after the update. Open your administrator profile and go to **Settings → Manage users → Edit** beside your name. Uncheck **Require PIN to open** and choose **Save**. If this is the only profile, Couch Fern opens it automatically and hides **Switch user** on Home. A saved admin PIN still protects user management when you enter without a PIN.

**Setting up a new TV?** Choose **+ Add user**, enter your name and choose **Save without PIN** or check **Require PIN to open** and set a four-digit PIN. To turn a lock back on later, use the same **Edit** screen.

**Sharing this TV?** With multiple profiles, Couch Fern opens the Users screen. Anyone with the remote can open any unlocked profile. An unlocked administrator gives everyone access to all channels and settings, including children and guests. Keep administrators locked if you need parental controls. Lock any other profiles with channel lists you want to keep private.

1. Open **Settings → Manage users → Add user**. Enter a name and select **Kids**, **Guest** or **Administrator**. Choose **Require PIN to open** separately for each profile. Additional administrators start with the lock selected.
2. For Kids or Guest, choose individual live channels or select a group. Press Right from the list to reach **Save channels**. If Couch Fern asks about an unlocked administrator, choose **Lock administrators** or **Keep unlocked**. You can change these choices later.
3. When adding a second user without a saved PIN, set a four-digit admin PIN. This shared PIN protects locked profiles and user management. Keep it safe. There is no email reset.
4. Use **Watch** beside Kids or Guest to start their session. Switching viewers leaves saved locks unchanged. Confirm the name on Home before handing over the remote. Choose **Home → Switch user** to change profiles.

Users share the saved services on this installation. Each user has separate favorites and viewing history. Kids and Guests see approved live channels in Home, Guide, Live TV and search. They cannot change account settings or access movies, series, catch-up or recordings. Existing Kids mode settings carry over as Parent and Kids.

New channels need approval, even in a group you selected. Channels marked as adult or in recognized adult categories are excluded. Providers can mislabel channels and live programming can change. Choose channels you trust. These controls apply inside Couch Fern on this TV only.

## Check the first few seconds of a channel

Choose **Try demo** and leave **Rewind live TV** on. In **Live TV**, select a channel and watch the preview for 15 seconds. Press Select again for full screen, then switch channels with Down and watch another 15 seconds.

If a channel starts with only one video segment available for rewind, the player gives the next playlist refresh about a second of extra time. Channels with more than one segment ready start as before. A brief wait between segments no longer flashes a second spinner. A longer interruption still shows the reconnect status.

This change passed local playback tests. Real streams and Fire TV devices can behave differently.

## Check the remote

1. Switch from **Guide** to **Live TV**. The highlight should move into Live TV without flashing a blank screen or jumping to Home. Try Movies, Series and Catch-up too.
2. Choose **All channels** and press Select on a channel. Its preview should start with the same row highlighted. Press Select again for full screen, then Back to return to that row.
3. To reach Home, move left to the sidebar and press Up from Live TV.

## Read short shows in the Guide

Highlight a short show to read the title and times below the grid. Narrow slots show a duration or a small marker. A partial slot can continue beyond the visible window. Hold Select for the same action menu as before.

For supported server guides, a gap in the current listing triggers a check of the same channel's short schedule. A channel can still have no listings if the provider supplies none.

## Check live playback

Choose **Try demo**. Leave **Stream format** on **Automatic** and **Rewind live TV** on for the first check. Watch a channel through several changes of scene. Check that playback resumes in sequence if the stream briefly stalls.

- On supported HLS channels, Couch Fern uses the stream's segment length to choose a playback buffer, targeting 10 to 30 seconds when enough video is available. Longer segments can mean a longer delay behind live.
- After a pause, the TV player keeps your place when the media is still available. To catch up yourself, open the player controls and select **Go live**. Media that the source never supplied or that has expired cannot be recovered.
- For server logins, selecting **MPEG-TS** now plays that format even with rewind enabled. In this mode you lose rewind and the Live TV record button. Existing recordings continue. The Guide can still schedule recordings on supported HLS channels.

## Check the new update screen

Once 0.1.28 is installed, open **Settings → Check for updates** again. If you are current, you will see your version and a confirmation. When a newer build is available, compare the two versions and check the download size before deciding. Fire OS still shows the final install prompt.

## Try the Guide with the remote

1. Highlight a show airing now or its channel name. Tap the center button once to watch full screen.
2. Tap again to see playback controls and the channel strip. Press Back to hide them. With the controls hidden, use Up or Down to change channels. Back returns to the original Guide selection.
3. Hold the center button for about half a second until the menu opens, then release. Play starts the channel. You can also change favorites. The Menu button opens the same actions.
4. On supported streams, choose **Record** to request the rest of the current show. Keep the app open and check **Recordings** for progress. Once recording, **Stop recording** keeps the part saved. Only record content you have permission to save.

The Guide changes have passed simulated remote tests. Playback and recording on a physical Fire TV still need confirmation.

## Test the TV keyboard

Use made-up text only. Leave out account details and real playlist links.

1. Go to **Settings → Add a service** or use the initial setup screen.
2. Highlight **Name** and press Select. The Couch Fern keyboard should open. Use the arrows and Select to type a few letters.
3. Press Back. The keyboard should close and keep the letters in the box. Press Select to reopen it.
4. Use **Next** or **Previous** to move between fields. Try **ABC** for capitals and **#+=** for symbols. Passwords are masked. **Done** highlights **Test and save** without submitting.
5. Choose **Playlist link** and try the address shortcuts. Press Back to leave the keyboard. Leave setup without saving the sample text.

## Get the next update from Couch Fern

1. Open **Settings → Check for updates**. From **Refresh all**, press Up once. If you already have the latest build, the app will say so.
2. When an update is available, choose **Yes, update** to download it or **Not now** to skip it. Couch Fern checks the download against GitHub's SHA-256 digest and checks the package, version and signing certificate.
3. If prompted, choose **Open settings** and allow **Couch Fern (test)** to install apps. Press Back to return. On some TVs, open **Settings → My Fire TV → Developer Options → Install unknown apps** yourself, then check again.
4. Confirm **Install** or **Update** on the system prompt. You can turn off Couch Fern's install permission afterward.

Couch Fern checks GitHub for app updates when you choose this option. Gridiron checks for catalog updates separately in the background. If your TV blocks installation from Couch Fern, Downloader code **9337910** is still available.

## Try the demo

Use **Try demo** for the sample Live TV channels. Sample streams require an internet connection. No channels or subscriptions are provided. In Live TV, select a channel for a preview. Select it again for full screen. Press Back to close any controls, then Back to return to the preview.

If something goes wrong, report the installed version, Fire OS version, last button pressed and any short error code. Leave out account details and logs.

This preview uses a test signing key and a separate app ID. The final app will install separately. Settings and recordings will not transfer to the final app.

[License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
