# Sharing & friends: design concepts

Mockups only; none of this is built yet. Sample content comes from *The War of the Worlds* (public domain).

## Instagram/TikTok Story cards (1080×1920)
| File | Style | Best for |
|---|---|---|
| story-1-index-card.png | The app's paper index card, tilted on a dark background. Tagline: "Чета на английски. Разбирам на български." | Default share. Matches the flashcards |
| story-2-annotated-page.png | The book page itself, with the word circled in ink and a handwritten footnote in Bulgarian | Feels personal, like a real annotated book |
| story-3-dictionary.png | Editorial dictionary entry: syllables, IPA, part of speech, numbered sense, example | "Word of the day" posts |
| story-4-cover-glow.png | The book's cover blurred into the background, with a glass panel | Colourful. Each book looks different |
| story-5-quiz.png | "Какво значи keenly?" with three options. Leaves room for Instagram's poll sticker | Engagement. The answer goes in the next Story |

Every card carries the Lexi wordmark. Footer copy is in Bulgarian.

## In-app sharing with friends
- **app-1-share-sheet.png**: opens from Look Up or from a saved word. It has:
  - a live preview, with a style picker for the 5 designs above
  - "Send to friends" (avatars)
  - Instagram Story, Save Image, Copy Link and More
- **app-2-friends-inbox.png**: a new **Friends** tab, Inbox segment. Words friends send arrive as index cards with their book and sentence, plus an optional message.
  - **Add to My Cards** copies the card into your flashcards.
  - **Reply** answers the friend.
- **app-3-friends-activity.png**: Activity segment.
  - A "Words this week" leaderboard on an index card.
  - A feed of friends finishing books, saving words and reaching streaks.
- **app-4-add-friends.png**: your personal "reading card":
  - a QR code (placeholder in the mockup), name, @username and stats
  - Share Invite Link, Scan Code, search by name or @username, and suggestions from contacts

## What it needs technically
- **Accounts** (Sign in with Apple), **usernames**, friend requests, an inbox of shared cards, and an activity feed. This needs a backend, for example CloudKit or Supabase/Firebase.
- **Push notifications** for "Мария sent you a word".
- **Story export:** render the card to an image, then share it to Instagram Stories through its URL scheme and pasteboard, or through the normal share sheet.
- **Invite links** that open the app, or the App Store if the app isn't installed (universal links).
- **Privacy:** activity sharing is opt-in, so users can hide what they read.
