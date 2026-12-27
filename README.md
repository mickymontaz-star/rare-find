# Rare Find

A daily trivia game with open questions. Many answers are right, and the rarest valid answer scores the most.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Live: https://rarefind-mmbm.surge.sh

## How it works
- One shared question per day. The day is the UTC date, so every player gets the same question.
- A free Pollinations model (`x-ai/grok-4.7`) states the relevant fact first, then rules the answer valid or not, and normalises it (for example nippon becomes japan).
- Rarity is counted from the answers seen on this device. There is no server, so it is a personal rarity score. The page says so.
- Streak and best score are kept in local storage. Errors are shown with a retry, and a failed judging is never counted.
- Sign in with the Pollinations Connect button. No key is pasted or stored.

Single static file, no backend. MIT license.
