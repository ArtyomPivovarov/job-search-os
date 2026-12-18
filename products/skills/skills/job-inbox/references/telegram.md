# Telegram Web messages

Only when `telegram_web` = on, only in a device or chat run. Lines marked [verify] are unconfirmed: check them on first use and tell the user what you found.

## Privacy first
Telegram holds the user's private life.
- Open only chats with people in the tracker whose channel is Telegram: match by @handle first (Profile `https://t.me/<handle>`, or `Telegram: @<handle>` in Notes), then by exact name.
- Do not open, read or summarize any other chat, even if its preview is visible; scroll the chat list only as far as needed to find those names.
- A stranger who wrote first has no tracker row and stays invisible. In chat, the user may name the person: then add the row and read that chat.

## Learn of and read a message
- Open `web.telegram.org`. A QR code or sign-in screen → stop: the user signs in themselves; never ask for or type a code.
- Open a chat by handle: `https://web.telegram.org/a/#@<handle>` [verify]; otherwise the search box with the exact handle.
- Read back to the last message already recorded in the row; scroll up no further.
- Key: `telegram:<handle>`.

## Send
- Type into the message field, re-read the field text and compare it with the approved text; a mismatch → do not send.
- Press Enter; confirm the message is the last one in the chat.
- Count it against `limit_telegram_per_day`.
- Never send files, join groups or channels, or start a chat with someone the user has not messaged before.

## Skip
- Public job channels: read by `job-search`, not here.
- With `telegram_web` = off, a row with a follow-up due becomes a task "<Company>: check Telegram for <name>".
