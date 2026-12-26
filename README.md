# Limitless Racing (Demo)

![Limitless Racing](logo.png)

Limitless Racing is an AI race engineer for iRacing. It talks to you while you drive, answers
questions when you press a button on your wheel, and writes a debrief after each session.

You need a Windows 10 or 11 PC with iRacing, a microphone (a headset is best) and an internet
connection for the first setup.

## 1. Install

1. Open the [latest release](https://github.com/ahmedhesham2020/limitless-racing/releases/latest) and, under
   **Assets**, download `Limitless.Racing.Setup.<version>.exe`. If the browser warns you, choose **Keep**.
2. Run it. Windows may say **"Windows protected your PC"**. This demo build isn't signed
   yet, so click **More info**, then **Run anyway**.
3. Click through the installer. It needs no admin rights. Leave **Create a desktop icon**
   ticked. If your PC doesn't have Microsoft WebView2 (Windows 11 does), the installer adds
   it. The app needs it to show its window.

**Updating from 0.1.0 or 0.2.0?** Close the app and run the new installer one last time. Your
settings, talk button, Telegram and voice are kept. From 0.3.0 the app updates itself.

## 2. First start: the setup

Open **Limitless Racing** from the desktop or the Start menu. The setup has three steps:

1. **Voice.** Click a voice to hear it. Pick the one you like and click **Download and
   continue**: about 520 MB, one time only. The voice comes first, then the speech model that
   lets you ask questions. It takes a few minutes, and you can carry on with the setup meanwhile.
2. **Talk button.** Click **Find my button**, then press the button on your wheel that you
   want to talk with. You can skip this and do it later from **Settings**.
3. **Telegram** (optional), to get each day's session logs on your phone:
   1. In Telegram, message **@BotFather** and send `/newbot`.
   2. Choose a name, then copy the **token** it gives you.
   3. Paste the token into the app.
   4. Send your new bot any message, such as "hi", then click **Connect**.
   5. When the app shows who messaged the bot, confirm that it's you.

   Never share the token.

Then click **Start racing**.

## 3. Driving

1. Click the big red **START**.
2. Start iRacing and get in the car. The engineer starts talking once you're on track.
3. To ask a question, press your talk button and speak, for example "how's the grip?",
   "what's my gap?" or "how many laps of fuel?".
4. Close the app when you're done. It sends that day's logs to your Telegram, if you set it
   up. To send them any time, click **Send logs now**.

**Open last debrief** shows the report from your last session.

**It can't hear you?** Open Windows Settings → Privacy & security → Microphone and allow
desktop apps to use the microphone.

## Updates

When you open the app, it looks for a new version. If there is one, a card shows what's new:

- **Update now** downloads it (about 130 MB), closes the app, installs it and opens it again.
- **Later** hides the card until you open the app again.

You can also check any time in **Settings → Updates**, or turn the automatic check off there.
The app never updates while your engineer is running, and only installs files signed by
Limitless Racing.

## Settings

Click **Settings**. Each part has its own page:

- **Voice:** click a voice to hear it and use it. A voice you don't have yet is downloaded
  first. If your engineer is running, the new voice speaks from the next START.
- **Sound:** can't hear him over the engine? Raise **Engineer volume**, and keep **Lower
  iRacing while he talks** on. **Test over engine noise** lets you try it without driving.
  **Play through** picks your headset or speakers.
- **Talk button:** find or change your wheel button. Press STOP first.
- **Telegram:** connect, send a test message or disconnect.
- **Updates:** check for a new version, install it, or turn the automatic check off.
- **About:** the version, your files and the guided setup.

## Where your files are

Your settings, Telegram details, debriefs, logs and voice models are in
`%LOCALAPPDATA%\Limitless Racing`. Uninstalling the app (Windows Settings → Apps) keeps them.
To remove them too, delete that folder.

## If something goes wrong

- **The window doesn't open and a message names WebView2:** install "WebView2 Runtime" from
  Microsoft, then open the app again.
- **iRacing stays quiet after a crash:** open Limitless Racing again while iRacing is
  running. It puts iRacing's volume back. You can also do it in Windows' volume mixer.
- **The update did not finish, or could not start:** nothing is lost. Download the newest
  installer from the [latest release](https://github.com/ahmedhesham2020/limitless-racing/releases/latest) and run it.

## Demo phase

This is a test build. It keeps a detailed log of what it does, including errors, the calls
it made, button presses and the questions you ask by voice. That log goes in the Telegram pack so problems can be found and
fixed. The log never contains your Telegram token or chat details.
