# Telegram Focus (Android)

Unofficial Telegram build that **blocks opening channels** — an anti-distraction client for people who doomscroll channel feeds. Chats, groups, calls, and everything else work exactly as in official Telegram.

> **Not affiliated with Telegram.** Telegram and the Telegram logo are trademarks of Telegram Messenger Inc. This project distributes GPL-licensed source code with a small functional patch.

## What changed

Two-file patch on top of upstream `DrKLO/Telegram` (13.4.4 / build 7407 at the time of the first release):

1. `TMessagesProj/src/main/java/org/telegram/messenger/MessagesController.java`
   In `checkCanOpenChat()` — channels are rejected from opening (covers list taps, search, deep links, notifications):
   ```java
   if (chat != null && ChatObject.isChannelAndNotMegaGroup(chat)) {
       return false;
   }
   ```
2. `TMessagesProj/src/main/res/values/strings.xml` — app renamed to **Telegram Focus** (trademark hygiene).

Channels still appear in global search results (by design), they just refuse to open.

## Releases

- APK (arm64-v8a only, ~73 MB): see [Releases](../../releases). Signed with the upstream test keystore, so Android will show the standard "unknown developer" warning — press *Install anyway*.

## Building yourself

```bash
git clone --depth 1 --recurse-submodules https://github.com/DrKLO/Telegram.git
# apply the two changes above (see the patch commit in this fork)
./gradlew :TMessagesProj_App:assembleDebug
# optional: strip to arm64, zipalign, sign
```

## License

Upstream code: GPL v2+ / GPL v3 (see upstream `LICENSE`). This patch carries the same license.
