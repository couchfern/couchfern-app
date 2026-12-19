# Couch Fern for Fire TV

**Test build 0.1.13 · Demo only**

For Fire OS 6 or later on devices that support Android apps. This APK does not run on Vega OS.

## Update to 0.1.13

1. Leave Couch Fern (test) installed. Open **Settings → Check for updates** and choose **Yes, update** (or **Yes** on older versions). If prompted, allow Couch Fern (test) to install apps and press Back.
2. For a first install, or if your TV blocks the in-app update, use Downloader code **9337910** or [app.apk](https://github.com/couchfern/couchfern-app/releases/latest/download/app.apk).
3. Confirm **Install** or **Update** on the Fire OS prompt, then **Open**. You can turn off the install permission afterward. Choose **Try demo** if setup appears. Check **Settings** for **Installed version 0.1.13**.

## Find a live channel or a show airing now

- In **Live TV**, select **Search** directly below **All channels**.
- In **Guide**, select **Search** at the top right. Far down the grid, hold Select on a channel or show and choose **Search** from the menu.
- Use the remote to type a channel name, number or part of a current show’s title. The keyboard previews matches. Select **Search** to filter the channel list or Guide. Select a result to watch as usual.
- **Back** closes the keyboard without changing your previous search. **Clear** or **Back** from the results restores the channel list.

Search covers channels available in your current mode, including across channel groups. The search text stays on your device. For missing schedules, Couch Fern can request a limited guide download from your service. If listings are incomplete, you can still search channel names and numbers. Movies and Series remain separate for on-demand titles.

## Choose channels for Kids mode

1. Open **Settings → Kids mode → Choose channels**. Select individual live channels or use **Allow group** to select the current channels in a group. Review the choices before saving.
2. From the channel list, press Right to reach **Save channels**. Enter the same four-digit parent PIN twice. Keep your PIN safe. There is no email reset.
3. Kids mode opens with the approved channels. Check Home and try searching in Live TV and Guide. Movies, series, catch-up, recordings and account settings stay hidden.
4. To return to your full account, choose **Settings → Exit kids mode** and enter the PIN. You can then edit the channel list, change the PIN or remove Kids mode in Settings. Choose **Start kids mode** before handing over the remote. Kids mode also returns when you leave or restart the app.

The PIN and channel list apply to this installation. New channels need approval, even in a group you chose. Channels marked as adult or in a recognized adult category are excluded. Programs can change on a live channel, and providers can mislabel channels. Choose channels you trust. These controls only apply inside Couch Fern.

## Choose a saved server

On the **Server login** form, open **Servers** beside the address to pick a saved server or enter an address manually. To remember a shortcut, enter a name and a server address once, open **Servers** and choose **Set default**. Future sign-in forms will fill in the name and address on that device. Enter the username and password separately. Use **Forget default** to remove the shortcut. This leaves any saved accounts in place.

The demo includes no private server preset. Use **Try demo** for playback. These controls have passed simulated remote tests and still need a physical Fire TV test.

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

Once 0.1.13 is installed, open **Settings → Check for updates** again. If you are current, you will see your version and a confirmation. When a newer build is available, compare the two versions and check the download size before deciding. Fire OS still shows the final install prompt.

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

Checks run only when you select the button. If your TV blocks installation from Couch Fern, Downloader code **9337910** is still available. The new playback behavior and redesigned screens still need testing on physical Fire TV devices.

## Try the demo

Use only **Try demo** for playback. Sample streams require an internet connection. No channels or subscriptions are provided. In Live TV, select a channel for a preview. Select it again for full screen. Press Back to close any controls, then Back to return to the preview.

If something goes wrong, report the installed version, Fire OS version, last button pressed and any short error code. Leave out account details and logs.

This preview uses a test signing key and a separate app ID. The final app will install separately. Settings and recordings will not transfer to the final app.

[License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

