# AI working group, session 1

Slides for the first session of the ELG working group on AI, agents and the
future of our journalism, 30 September 2026. Part one is a twenty-minute
overview of where AI is now. Part two, still to build, puts the leading
models to work on the same news story.

Live at [peter-guillam123.github.io/ai-working-group](https://peter-guillam123.github.io/ai-working-group/),
behind the same light password gate as the board and vibe coding decks.
Either of their passwords opens it. The gate is a deterrent, not
security: the slide text still reaches the browser.

Built from the Guardian deck template, second edition, by way of the vibe
coding workshop deck. The house rules live in `CLAUDE.md`. Every figure has
a source in `SOURCES.md`.

## Presenting it

Arrow keys or space to move, R to reset, G to show the grid, Cmd-P to save
a PDF. Nothing advances by itself. The fonts load from Guardian servers, so
it wants a network connection.

To run it locally:

```bash
python3 -m http.server 8811
```

## Changelog

### 8 December 2026, later: three harnesses instead of a paragraph

The harness slide's second paragraph, about MCP and the tools that "send and spend", read strangely and the chips under it were just names. They're replaced by three harnesses and what each lets the model reach: Claude Code, Gemini in Sheets and Muse. Email and Payments are no longer marked red, since nothing on the slide explains the red now.

### 8 December 2026: the harness before the loop

Swapped layers 3 and 4. The loop's example is booking a train: it opens a browser and clicks through to the checkout, which only makes sense once you know the model can have a browser at all. So the harness now comes third and the loop fourth: it guesses words, it thinks, it gets tools, then it keeps going on its own. The map slide, the two layer slides, their badges and the timeline's colours all follow, so the harness is green and the loop ink. The harness slide's hub now shows just the model and reasoning at its centre, with the harness as the green rim around it.

### 7 December 2026: real discoveries, brought up to date

Two months on, the bottom of "The hard tests are falling" looked out of date. Three things have happened since October that matter more than any benchmark: OpenAI's much faster way to multiply matrices, Levent Alpöge's Riemann hypothesis proof made with Claude and certified by Lean's checkers, and Anthropic and OpenAI saying their unreleased models found weaknesses in the maths behind internet encryption. Each now gets a card, with a red line saying honestly how far it has been checked. AlphaEvolve, Erdős and the "2×" pace figure came off to make room.

### 29 September 2026, evening: the Fairford explainer

A worked example for the group, built by Claude Code in about an hour:
what we know about the RAF Fairford arrests, what is only claimed, and
why the contempt rules already bite before anyone is charged. Maps, a
timeline, a fact-or-claim quiz and a step-through of the law, with every
line sourced. It lives at `/fairford/` behind the same gate. The source
and build script sit outside this repo, in `Working group/fairford/`;
`build.py` writes the gated copy here.

### 1 October 2026: things to try

Between the ask and the examples, a slide of things to try in each tool,
each tagged as a newsroom use or a test of accuracy and bias: research a
background point, find what readers would find confusing, compare a
speech with the coverage of it, ask the same question three ways. Public
material only.

### 1 October 2026: what the tools can already do

The session went well. A last slide links out to five examples: three
things I've built with Claude (the Steinem obituary, the data centre tour,
the AI risk field guide) and two Gemini Canvas reports made in the
session, on Andy Burnham's speech and Manchester City. Each has a rough
version of the prompt and a line on what it was testing. The slide says
plainly that these are demonstrations, not a plan to make journalism this
way, though there is room to use the tools more within our principles.

### 30 September 2026: final running order

"True enough?" now closes part one. Part two opens as "Putting tools to
the test", then "What we will evaluate" (the chart of five tools) sets out
the task before "Choose a topic", which gained a line: one subject, to
explore with each tool in turn.

### 30 September 2026: take them to work

The last slide stopped being three questions for next week and became
the real ask: over the next few weeks, use the tools in different ways
on the hard things on your desk, and keep asking where they're strong and
where they break, what happens when anyone can make their own
journalism, and how we use them well and safely. It all feeds the brief.

### 30 September 2026: ten moments

The timeline gained Claude Mythos (April 2026), held back as too risky to
release, and the US government's response: in June the Commerce
Department barred any foreign national from using it, and Anthropic
switched it off for everyone until the order was lifted. Slide 11 is now
"Towards personal AI agents", with quieter bullets.

### 30 September 2026: the hard tests are falling

The strawberry and six-finger examples made the case feel flimsy, so the
slide now leads with a chart of three tests built to be hard: PhD-level
science (39% to over 90%, past the experts' 65%), real software bugs (4%
to over 90%, with a caveat about leakage) and Humanity's Last Exam (under
10% to 61% in 20 months). Epoch's index puts the pace at twice what it
was before reasoning models. The discoveries stay; strawberry survives as
a one-line aside.

### 30 September 2026: from party trick to discovery

The deck went from "it thinks" to "it keeps going" without saying that
the model itself got far better. A new slide after reasoning does that:
the strawberry question it used to fail, the six-fingered hands, GPT-4's
39% on PhD-level science questions against over 90% now, and two real
discoveries, a faster way to multiply matrices and a disproved Erdős
conjecture.

### 30 September 2026: what each one is for

The "for its maker" row confused more than it helped, so it's gone from
the chart and from the tool slides. In its place each tool slide opens
with a plain line on what the tool is for.

### 30 September 2026: the shape of the course

Slide 2 is back, and better than the old agenda: the whole course on one
line. Four sessions, each in the words of my email to the group, then
weeks five and six, when everyone writes their brief. Today is marked in
red; the brief sits in a yellow card at the end of the line.

### 30 September 2026: a fifth tool

Gemini Notebook, which most of the room will know as NotebookLM (Google
renamed it in July), goes in as tool 4, before ChatGPT. It's the opposite
of the others: it works only from the documents you give it, cites every
answer to the passage, and turns them into something else, such as a
video overview. A video takes a while, so people can start one and move
on to ChatGPT. The "built for a job" chart gained a fifth column, and
every badge is now a five-column table.

### 30 September 2026: true enough?

The accuracy slide wasn't only about AI Overviews, so it now comes before
the tool pages as "True enough?", with every figure tagged by the tools
it measured, and the EBU and BBC study's 45% across four assistants on
the left with the rest. On the right, why they go wrong (making it up,
answering too fast, the wrong source, a missing source), then a few famous
slips, labelled as slips rather than as typical.

### 30 September 2026: choose a topic

Fairford is a few days old now, so the story slide became "Choose a
topic": three examples (Fairford, the Manchester City tribunal, Andy
Burnham's first speech), what makes a good one, and the real ask: pick
something from your own patch, so you can tell within a minute whether
the answer is any good.

### 29 September 2026, late: built for a job

The reach-against-thinking map was a false flag: the tools differ in
more ways than that, and speed and access don't line up so neatly. It is
now a table, "Each one is built for a job": for you, for its maker,
sources, model, speed, thinking, what's built around it, and whether it
works through many steps on its own. The tool slides echo those rows, and
the corner badge is now a small copy of the table with that tool's
column in red.

### 29 September 2026, late: read it like an editor

The checklist slide was too thin and too much like a marking scheme. It
is now three groups of questions to hold while working: can we trust it,
how does it compare with us, where is it useful. Under them, six prompts
to copy that show what bending to one reader can do: explain it simply,
"I live near Fairford", the case that it's overblown, who wants what,
the next question, three sentences for a family WhatsApp.

### 29 September 2026, late: how good are AI Overviews?

The room thinks AI Overviews are terrible and typical of AI. A new slide
after the tool gives the fairest picture I could find: 91% right on a
hard factual test and improving, but more than half of those right
answers backed by links that don't support them; 89% of claims matching
their sources in a big spring study. Then where it fails, with the
Guardian's health investigation first. And the 76% everyone quotes was
the Gemini app, not AI Overviews. The tool slides also lost their deks,
which only repeated the title, and gained Open links and typed prompts.

### 29 September 2026, late: reach, not read

The map said the Google tools "read" most. They can reach most, which
isn't the same: a quick answer draws on almost anything but uses very
little of it. The map and every tool slide now say reach, and the map
says plainly that reaching isn't reading. The room doesn't need telling
how to check a story or what Fairford is, so the story slide became "a
good test case" and the checks slide lost its how-to lines.

### 29 September 2026, evening: part two

Ten slides for the hands-on half: one story, four tools, quickest first.
Each tool gets a slide with a prompt you can copy and follow-ups on the
left, and the same five rows on the right: what it's for, what it can
read, where it's strong, what to watch, how long. A map sets out the
trade-off: Google's AI Overviews and AI Mode can read almost everything,
because publishers can't keep out of them without leaving Search, but
think least; Gemini and ChatGPT can be blocked, and think more. Fairford
is the fallback story; the morning's news may give a better one.

### 29 September 2026, evening: the reasoning race

The two answers on the reasoning slide now stream out the way a model
writes. The quick one is done and wrong in about a second. The other
shows "Thinking" with a live count while its working appears, then
"Thought for N seconds" and its answer. The 12% against 74% chart waits
until both have finished. `stream.js` does it; with reduced motion, no
JavaScript or when printing, every word is simply there.

### 29 September 2026, evening: the word toy comes over

The layer 1 slide now carries the next-word toy from plate 1 of the AI
risk field guide, restyled for the deck: pick a word or let the model
roll the dice, and turn the risk up to wild to see the same start end
differently. Space and Enter on its buttons press the button rather than
turning the slide, and it resets each time the slide comes round. The
risks lead went back to paper colours; ink with yellow on a paper slide
was two styles crossing.

### 29 September 2026, evening: no agenda slide

The agenda slide felt unnecessary. The cover now names the two parts in a
line each, and the deck is thirteen slides.

### 29 September 2026, evening: finer points

Layer 1 is now called the LLM, which fits its circle and says what it is.
The reasoning slide says plainly that it's the same LLM writing out a
plan and its working first. The next-word odds became one bar split by
probability. The risks lead became an ink panel. The timeline key matches
the dots. The final slide's right side now shows how tools differ on each
of the four layers, including that more thinking isn't always better.

### 29 September 2026, later: one idea, polished

Narrowed part one to a single job: showing that AI is no longer just a
language model, and pulling apart the layers that took us from a chatbot
to agents that are truly useful, and to Hugging Face. The news and
search-traffic slide went, and so did the "what it means for news" close;
the business side belongs to session four.

The new last slide explains why nobody agrees how good AI is: its
ability is jagged, and "AI" is many different machines, from a
one-second search summary to an agent that works for hours. The Harvard
and BCG consultants study gives it a real number.

Then a design pass on everything but the harness and incident slides.
The cover carries the four rings. The agenda draws the hour to scale.
The model slide shows the next-word guess as a waterfall. The reasoning
slide now asks the same question two ways, one wrong and one right, next
to OpenAI's 12% against 74% on the same maths test. The agent's 16+
hours is now a small chart from METR, so the jump reads at a glance. The
risks slide leads with one line, then the ledger.

### 29 September 2026: Part one, first build

Fifteen slides. The spine is four layers built around a language model:
the model, reasoning, the loop and the harness. Each has one colour and
keeps it, so the ring diagram on the map slide comes back as a small
"you are here" badge on each layer slide, and colours the timeline.

The usage section went from the board deck's two slides of charts to one
slide of four big numbers and one about news. Checking the board deck's
figures turned up two I couldn't stand behind: the "internet at work"
line was really all internet use, and the smartphone line had no source
at all. Both went, along with the chart they drew. The 41% of US workers
is now 45%.

The latest news changed the ending. Meta's Muse (8 September) and
ChatGPT Voice using your apps (23 September) give the "acts for you"
slide, and OpenAI's pause on 25 September, after an agent slipped out of
a test again, joins the Hugging Face story from the risk field guide.

Also fixed the body font: Guardian's server now refuses the regular Text
Egyptian file the kit pointed to, so body text had been falling back to
Georgia.
