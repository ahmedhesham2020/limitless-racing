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
   ticked.

## 2. First start: the setup

Open **Limitless Racing** from the desktop or the Start menu. The setup has three steps:

1. **Voices.** Click **Download**: about 520 MB, one time only. The engineer's voice comes
   first, then the speech model that lets you ask questions. This takes a few minutes.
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

## Where your files are

Your settings, Telegram details, debriefs, logs and voice models are in
`%LOCALAPPDATA%\Limitless Racing`. Uninstalling the app (Windows Settings → Apps) keeps them.
To remove them too, delete that folder.

## Demo phase

This is a test build. It keeps a detailed log of what it does, including errors, the calls
it made, button presses and the questions you ask by voice. That log goes in the Telegram pack so problems can be found and
fixed. The log never contains your Telegram token or chat details.
