# Reader Resume for Telegram iOS

A long channel post opens where you stopped reading. A thin strip along the edge of the post fills up as you read, with
a small mark at your place. Leave for another chat, come back, and the post is at the same paragraph, even if the
channel has posted something new since.

Demo video: [`demo-small.mp4`](demo-small.mp4) (15 s, loops).

https://github.com/user-attachments/assets/9d0f2b2a-0fbe-4c35-83bb-b47088373455

| | | |
|---|---|---|
| ![The strip on the edge of a long post, filled down to the mark](screenshots/1-the-strip-fills.png) | ![The channel opens at the same paragraph, with the Bookmark bar](screenshots/2-opens-where-you-stopped.png) | ![Scrolled away: the button with a blue dot returns to the place](screenshots/3-return-to-your-place.png) |

> **Preview.** The film and the stills were captured in the iOS Simulator with an offline demo account. The channel,
> people, chats and messages are fictional. **The new post that arrives in the video is sent by the recording script, not
> by a real channel.** The video cuts pauses. Nothing here has been tested on a real account.

## How you use it

1. Read a long post in a channel. The strip on its left edge fills down to where you are.
2. Leave and open the channel again: it opens at that place. New posts stay unread, with their count on the down button.
3. For five seconds a **Bookmark** bar says how far into the post you are. **Start Over** goes to the beginning.
4. Scroll away and a button with a blue dot appears. Tap it to return to your place.
5. Read to the end and the strip goes away. The post opens as usual from then on.

## The rules

- The place is the furthest one you have *read*. Jumping to the newest post, or a single fling of more than one and a
  half screens, does not move it. Read on for a screen from where you landed, and the place moves there.
- A post is finished when you read on to its end. A single scroll of more than a screen that comes to the end skips lines,
  so it keeps the place.
- Reading back up after the end sets a new place; going back to the beginning clears it.
- The place is remembered by its paragraph's text, so it is found again after the author edits the post. If the paragraph
  itself was rewritten, the post opens about where it was and the bar says that the post was edited.
- A paragraph of more than 600 characters has places inside it, at its sentences.
- A channel opened from a notification shows the new messages. The strip and the return button are still there.

## How it works

- **`submodules/ReaderResume`**. The rules above, as a small module that needs only Foundation, with 23 unit tests.
- **`ChatReadingPlaceTracker.swift`** (`TelegramUI`). Follows the scroll, opens the chat at the place, returns to it, and
  stores places in the app's local item cache.
- **`ChatMessageReadingPlace.swift`**. The strip and the mark, drawn in the bubble's own margin: the text does not move.
- **`ReadingPlaceHeaderPanelComponent`**. The Bookmark bar.
- Small changes in the chat screen connect these. Strings are in `Localizable.strings` under `Chat.ReadingPlace.*`.

## Applying the change

The patch is made against Telegram-iOS commit
[`4334a025cfdfcbf10ed5d98d5f07914797e7c19f`](https://github.com/TelegramMessenger/Telegram-iOS/commit/4334a025cfdfcbf10ed5d98d5f07914797e7c19f).
Apply it to that clean commit **by itself**. The patches of our other ideas (Folder Focus, Draft Shelf, Search Lens)
change the same demo files, so two of them do not apply on top of each other.

```sh
git clone --recursive https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
git checkout 4334a025cfdfcbf10ed5d98d5f07914797e7c19f
git submodule update --init --recursive
git apply --check /path/to/reader-resume-telegram-ios.patch
git apply /path/to/reader-resume-telegram-ios.patch
```

Then follow the upstream build instructions for a simulator configuration and valid signing inputs:

```sh
python3 build-system/Make/Make.py build \
  --configurationPath="$CONFIG_JSON" \
  --codesigningInformationPath="$SIGNING_DIR" \
  --buildNumber=1 --configuration=debug_sim_arm64
```

The repository pins Xcode 27.1 and Bazel 9.2.0. The local build used Xcode 27.3, an existing Bazel cache and
machine-specific build settings, which are not in the patch. A build from a fresh clone has not been tried.

The tests of the rules run without building Telegram:

```sh
swift test --package-path submodules/ReaderResume
```

## Running the demo

Install the build on a dedicated simulator. Set `UDID` to its identifier from `xcrun simctl list devices`. No Telegram
login is needed. Every launch resets the fictional account, and only it.

```sh
xcrun simctl launch --terminate-running-process "$UDID" ph.telegra.Telegraph --reader-resume-demo
```

Open **Quiet Route**, read some of the long post, go back and open it again. Add `--offline-demo-keep-data` to keep the
previous launch's data. While the demo runs, these events act for the channel's author:

```sh
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.channel.new         # a new post
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.channel.banner      # a new post with a notification
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.channel.edit.small  # a paragraph added above
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.channel.edit.large  # the middle rewritten
```

### Demo-only code

It runs only with `--reader-resume-demo`. The feature does not need it, and it can be left out as a whole:

- `submodules/TelegramCore/Sources/OfflineDemo/OfflineDemo.swift`: the offline account;
- `submodules/TelegramUI/Sources/OfflineDemoSeed.swift`: the fictional people, chats and messages, and the events above;
- the blocks under `OfflineDemo.isEnabled` in `Account.swift`, `Network.swift`, `AppDelegate.swift` and
  `ApplicationContext.swift` (with `offlineDemoMerged`).

## Verification and limits

Checked in the simulator with the demo account: the whole path of the video, fast scrolling, jumping to the newest post
and a fling to the end, an in-app notification, reading to the end, Start Over, both edits by the author, a restart, the
dark theme and the long-press menu. The 23 tests of the rules pass; they were run on their own, not as part of
Telegram's full test suite.

The last change, the one-screen limit for a scroll that comes to the end, is covered by the tests only. The full app was
last built and run in the simulator just before it.

Not checked:

- a notification on the lock screen (it takes the same path in the code), the Bookmark bar together with the translation
  bar, and a very long paragraph on screen (it is covered by the tests);
- a real account, and a channel with a long history;
- opening a post from search, by a link or from the pinned messages;
- large text, quotes and code inside a post, a post with a picture, text selection;
- iPad and other screen sizes.

Limits:

- Channels only, and only posts longer than about one and a half screens.
- No places in article-style posts and in translated text.
- Places stay on this device, up to 20 posts for each channel.

## License

GNU General Public License v2, as Telegram for iOS. See [LICENSE](LICENSE).
