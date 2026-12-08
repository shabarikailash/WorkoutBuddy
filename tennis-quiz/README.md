# Which tennis player are you?

A one-page, shareable personality quiz. 15 questions (practice court, press room, date night, hobbies), 16 players, result card with a "Share on X" button.

- Everything lives in `index.html` (no build step, no backend).
- Share links look like `yoursite.com/#federer`; opening one shows that result with a "Find out which player you are" button.
- Keys 1–6 answer, Backspace goes back.

## Deploy on Vercel (free)
1. On vercel.com: Add New → Project → import this GitHub repo.
2. Set **Root Directory** to `tennis-quiz`. Framework preset: Other. No build command.
3. Deploy. You get `your-project.vercel.app`. (Live now: https://which-tennis-player.vercel.app)
4. Make `og:image` / `twitter:image` in `index.html` absolute (`https://your-project.vercel.app/og.png`) so X shows the big preview card.

Or from a terminal: `npx vercel --prod` inside `tennis-quiz/`.

## Edit the quiz
- Players: the `P` object (name, tag, blurb, surface...).
- Questions: the `Q` array. Each answer is `['text', {F:3, A:1}]`: the points it gives each player.
