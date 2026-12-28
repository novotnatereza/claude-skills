---
name: podcast-quotes
description: Picks social-media quotes from a Kecky & Cecky podcast episode transcript (usually a Descript project) for reels, quote cards and carousel posts. Use when Tereza asks for "quotes", "citáty", "quotes na social media", "20 quotes for the podcast", reel ideas from an episode, asks to cut reels in Descript ("sestřihej reels"), or says "like we did for Denda / Zuzka". Works from a Descript project name, a pasted transcript or a .docx transcript.
---

# Podcast quotes for Kecky & Cecky

Kecky & Cecky is a Czech running podcast hosted by Terka and Anička: "místo, kde se běh potkává s ženským světem". Each episode has one guest. Quotes from the guest become:
- **reels**: a short audio or video clip with a hook title, e.g. `Reel 3 – Ženy nemají prostor`
- **quote cards**: an image with the quote on it (`quote1.png`, …)
- **carousel posts**: pink scalloped frames with a short line of text over guest photos

The files live in `~/Documents/projekty/keckycecky/<guest>/` (with `reels/` and `pics/` subfolders).

## 1. Get the transcript
- **Descript:** use `search_drive` or `list_projects` to find the project, then call `export_transcript` with `format: txt`, `include_speaker_labels: changes` and `timecodes: {on_paragraphs: true}`. If the output is large, read the saved file in full.
- **.docx:** run `textutil -convert txt -stdout file.docx`.
- Read the **whole** episode before picking anything. The best lines are often in the second half and in the closing quiz.

## 2. Pick the quotes (default: 20)
- **Who speaks:** the guest only. Use a host line only when it sets up the guest's answer.
- **The test:** each quote must make sense to someone scrolling with no context, and should make them want to hear the episode.
- **Range:** cover the whole arc of the episode, not just the main topic:
  - origin story (how they got into running or their field)
  - turning points, setbacks and honest struggles
  - women's experience: sport, work, body, being compared with men
  - expert insight, explained plainly (metaphors are gold)
  - myth-busting and contrarian takes on running trends
  - humour, self-irony and one-liners from the quiz
  - practical takeaways for listeners
- **Length:** quotes can run **up to 40 seconds** of speech (about 90–110 words); most should be reel-length passages of 25–40 s, not one-liners. Work out the length from the timecodes, show it as "~N s", and list a few short one-liners separately for the carousel.
- **Plenty of factual quotes ("věcné"):** Tereza wants listeners to learn something. About half or more of the quotes should teach something: how the body or the guest's field works, myth-busting, how to read studies, practical training advice. Mark these `fact: true` so they get a "Věcné" badge and filter.
- **Order:** group the quotes by theme and keep them in episode order inside each group.

### What Tereza picks (learned on the Zuzka episode)
She marked 9 of the 20 as "top výběr" and rejected 1. Weight toward what she picked:
- **Funny, and recognisable to any runner with a watch:** "Od stresu ulevíš stresem" (the zone-two worry), "Zóna pět, myslela jsem, že je to místo". This was her strongest pick ("top hodně dobrý").
- **A concrete women's experience with a punchline:** "Vezmi si sukni… who cares?", "Nech si narůst vagínu".
- **Science explained through an everyday image:** "Buňka není blbá" (cell power plants), "Běh je pro tělo stres", "Umíráme, abychom žili".
- **Myth-busting with a clear takeaway:** office day + intervals, "Nejde o vysekanýho důchodce" (strength and breaking a hip), "Světe, div se: myš není člověk" (reading studies), "Trénink musí bejt variabilní".
- **Self-irony from the guest:** "Běh, abych nemusela přemejšlet nad vědou".

What she dropped or didn't pick:
- the childhood origin story (the bad coach), even though it's funny
- the PhD and career path
- the guest's lifestyle details (tea in a thermos, "I'm not a trail runner")

Lean less on biography. Lean more on **"I learned something, and I'd send this to a running friend."**

### Review loop
- The artifact lets her comment on each quote card:
  - `top výběr` → set `pick: true`. The quote gets a "Tvůj výběr ★" badge and appears under that filter.
  - `nepoužít` → drop the quote and replace it with a new factual one, so there are still 20.
- After every comment: rebuild the page, reply in the thread, and resolve the thread unless something still needs checking (for example a [bracketed] word).
- She then moves the picks to a Notion page ("<Guest> – top reels" in Kecky cecky dokumenty), ranked and with a posting plan. That page is the input for cutting reels.

## 3. Clean the text, but keep it verbatim
- Remove fillers (eh, jakoby, prostě, že jo, jo), repeated words and false starts.
- **Keep the guest's spoken Czech** (bejt, cejtit, chlapama). Don't turn it into written Czech; her voice is the point.
- Never add meaning. If the transcript dropped a word, add it in `[brackets]` and flag it for checking in the audio.
- Use `…` where you cut a passage.
- Take the timecodes from the transcript. They point to the raw Descript project, so the final edit may differ.

## 4. Output format
For each quote:

```
### N. <Hook title – 2–5 words, Czech, reel-style>
> "<cleaned quote>"
`[mm:ss]` · <Reel | Quote card | Carousel> · <theme>
```

After the list, add:
- **Top 5 for reels:** the strongest picks, with a one-line reason each.
- **Check before posting:** health or science claims to fact-check, sensitive lines (named people, colleagues, employers), and sponsor mentions. Quote only what the guest would be comfortable seeing on a big pink card.

## 5. Save and show it
- Write the quotes once, as `~/Documents/projekty/keckycecky/<guest>/<guest>-quotes.json`. Each quote is an object: `{t, tc, s, use, theme, q, fact, note?}`. Generate `<guest>-quotes.md` from that file.
- Show them in an **artifact** Tereza can read. Use the Kecky & Cecky look: magenta #e63cbf, white cards, Poppins, and a scalloped edge like the carousel.
  - **Filters:** All / Reels / Věcné / To check, plus a Copy button on each quote.
  - **Sections at the end:** the Top 5 and the check list.
  - **Publishing:** the artifact tool can only attach files from the working folder. Copy the HTML there to publish it, then delete the copy.
- In the reply, give the link and a short summary, not every quote again.

## 6. Cut the reels in Descript (when asked)
- **Source:** the guest's video composition (e.g. `zuzkavideo`). Take audio and video from the .MOV only, not the separate mp3s.
- **Finding the clips:** the quote timecodes come from the *edited audio* composition, so they won't match the raw video. Give Agent Underlord the exact wording of each quote and let it find the clips by text. Use `create_social_clips` on the video composition.
- **Style, copied from the Denda reels** (`denda/reels/*.mp4`, 1080×1920):
  - **Opening title card, about 1.5 s:** white background, the hook title in Poppins ExtraBold, black and left-aligned. The last word or words sit on a solid magenta #E63CBF box with white text. Below it, a small magenta label in tracked capitals: `<JMÉNO HOSTA> × KECKY & CECKY`.
  - **Then the guest:** cropped vertically, head and shoulders, with the microphone visible.
  - **Captions:** Poppins Bold, white, up to 3 lines, in the lower third on a semi-transparent black box. The highlighted word is magenta on a white pill.
  - No music and no emoji.
- **Poppins everywhere:** say so explicitly, for the title, the label and the captions. Underlord otherwise falls back to Manrope or Plus Jakarta Sans.
- **Length:** at most 40 s including the title card. Ask Underlord to cut host interjections, pauses and fillers, and name the start and end sentence of each clip. The first pass usually runs long, so plan a tightening follow-up.
- **Names:** call the compositions `Reel N – <hook title>`, in the order from the Notion page.
- **Afterwards:** check each reel in Descript for:
  - whether Underlord cut part of the quote while tightening
  - misheard words in the captions
  - the [bracketed] words
