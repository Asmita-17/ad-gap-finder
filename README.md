# Ad gap finder

**Try it:** https://asmita-17.github.io/ad-gap-finder/

Brands ask customers what worries them, and they run ads. Those two things often sit in different places. This tool puts them side by side and shows **which customer worries no ad answers**.

![The report, with one block for each ad and pink blocks for the ads that answer a worry](screenshot.png)

## What it does

1. **Reads the research.** Paste survey answers or interview notes, or upload an Excel, CSV or text file.
2. **Reads the ads.** Paste ad text or add screenshots.
3. **Matches them.** Every ad is checked against every worry, and shown as one block in a grid.
4. **Suggests what to do next.** You get rewrites of current lines, new ad ideas and one campaign brief. Each one names the worry it comes from.

## The example

The page opens with a real example that I checked by hand on 27 December 2026: a survey of 25 women about hair removal, and 43 live Bombae image ads from the public Meta Ad Library.

| What women said | Women | Ads that answer it |
| --- | --- | --- |
| Hair will grow back thicker | 20 of 20 | 1 of 43 |
| I already use a razor | 15 of 20 | 6 of 43 |
| It may leave dark marks | 12 of 20 | 0 of 43 |
| It may hurt or cut me | 3 of 5 | 35 of 43 |

I asked 20 women in person and 5 through an online form. The two groups got different questions, so the totals differ. Only group totals are in this project, with no personal details.

## Use it with your own data

The example works without a key. To run your own research, add a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

- The key stays in your browser tab and is sent only to Google.
- There is no server. Your research and ads are sent to Google only when you press "Find the gaps".
- Your research, ads and last report are saved in your own browser.
- Take out names, phone numbers and anything private first. On the free plan, Google may use what you send to improve its products.

## How it keeps the AI honest

- The AI must copy a quote from the research for each worry. The page checks that the quote is really there, and marks it if it isn't.
- The page counts the ads itself, so the AI doesn't do the maths.
- An idea with a skin or health claim must say what proof it needs first.

## Limits

- It finds missing messages. It can't tell which ads sell, because the Ad Library doesn't show spend or sales for these ads.
- 25 women is a small group. Treat the example as an early sign, not proof.
- The example covers image ads only, not videos.
- You add the ads yourself. It doesn't collect them for you.

## Built with

One HTML file with plain JavaScript and the Gemini API. No framework and no backend. I did the research and planned how the tool works, and used AI tools to help write the code.

---
Asmita Parmar. This is an independent project, not connected to Bombae, Bombay Shaving Company, Meta or Google.
