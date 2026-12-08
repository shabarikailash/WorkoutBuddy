# Which tennis player are you?

A one-page, shareable personality quiz. 15 questions (practice court, press room, date night, hobbies), 16 players, result card with a "Share on X" button.

- Everything lives in `index.html` (no build step, no backend).
- Share links look like `yoursite.com/#federer`; opening one shows that result with a "Find out which player you are" button.
- Keys 1–6 answer, Backspace goes back.

## Deploy (free)
1. GitHub Pages: repo Settings → Pages → deploy from branch, folder `/tennis-quiz` (or copy this folder to its own repo).
2. Or drag the folder onto Netlify Drop / Vercel.
3. Then set `SITE_URL` near the top of the script, and make `og:image` / `twitter:image` absolute URLs (add a 1200×630 `og.png`) so tweets show a big preview card.

## Edit the quiz
- Players: the `P` object (name, tag, blurb, surface...).
- Questions: the `Q` array. Each answer is `['text', {F:3, A:1}]`: the points it gives each player.
