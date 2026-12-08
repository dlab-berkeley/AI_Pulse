# D-Lab AI Pulse

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

AI Pulse is UC Berkeley D-Lab's bi-weekly online workshop series on AI tools for research and academia. Sessions run 50 minutes and alternate between **wide-view sessions** on where AI actually stands and **hands-on sessions** that walk through specific tools, with discussion running throughout rather than saved for the end.

No prior experience with AI tools required! Check out D-Lab's [Workshop Catalog](https://dlab-berkeley.github.io/dlab-workshops/) to browse all workshops.

---

## Fall 2026

Bi-weekly on Tuesdays, opening 1 September 2026. Slides and materials are published here after each session runs.

### Session 1 (September 1, 2026): The State of AI

**Wide-view** | [Materials](Workshops/Fall-2026/2026-09-01_State_of_AI/)

In this workshop we will discuss how AI arrived at where it stands today, and where it has been used effectively, and where it hasn't. We start with the many ways of interacting with AI, from chats to agentic workflows, then turn to practical concerns such as which model tier is appropriate for each task. Participants should leave with a map of the current tools, applications and buzzwords, and a sense of where to start.

### Session 2 (September 15, 2026): The Major AI Ecosystems — Anthropic and OpenAI

**Hands-on** | [Materials](Workshops/Fall-2026/2026-09-15_AI_Ecosystems/)

As AI subscriptions become a real expense rather than a token one, one of the first questions after deciding to get hands-on is which environment to sign up for. In this workshop we will compare the two largest, Anthropic's and OpenAI's, looking at what they have in common and where they genuinely differ, along with the practical details: what each plan costs, what comes for free, what each company is building beyond the chat window, and what they do with your data. Participants should leave knowing which ecosystem best fits their own work and budget, and how to get started.

### Session 3 (September 29, 2026): AI in the News

**Wide-view** | [Materials](Workshops/Fall-2026/2026-09-29_AI_in_the_News/)

In just a few years, AI went from a novelty you tried online to a fixture in the news. In this workshop we will go through a handful of the most consequential AI stories of the past year, from stand-offs with defence agencies to models breaking containment, unpacking the technical terms and following each one through to how it actually ended. For each we will propose a set of open questions, ethical, social and political, and open the floor. Participants should leave with a clear picture of stories they may only have half-followed, and with a range of views on what those stories mean, gathered from across the campus community.

### Session 4 (October 13, 2026): AI for Teaching, Learning and Collaborating

**Hands-on** | [Materials](Workshops/Fall-2026/2026-10-13_Teaching_Learning_Collaborating/)

This workshop looks at how AI is changing three everyday bottlenecks of academic life: learning, teaching, and working with other people. We start from the problems rather than the tools, then work through each one using Gemini Notebook (formerly NotebookLM) and others, with real course and research materials. We close on the question every instructor now faces, which is no longer whether students use AI but what to do about it. Participants should leave with workflows they can use on Monday.

### Session 5 (October 27, 2026): AI in Science: Workflows

**Wide-view** | [Materials](Workshops/Fall-2026/2026-10-27_AI_in_Science_Workflows/)

We walk through recent cases where researchers used AI to do real scientific work, following each one through the whole workflow: what made the problem a good fit in the first place, how the work was broken into pieces, what guardrails were put around it, what a person still had to check by hand, and where things went wrong. The cases come from across the disciplines by design. What transfers between fields is the task you hand to the AI, not the research question it sits inside, so the most useful idea of the session may well come from a field that is not your own. Participants should leave with a set of approaches they can map onto their own work, and a better sense of which of their problems are worth trying this on.

### Session 6 (November 10, 2026): AI in Science: Tools

**Hands-on** | [Materials](Workshops/Fall-2026/2026-11-10_AI_in_Science_Tools/)

We walk through the AI tools researchers can use today across a whole project: searching and screening the literature, asking questions of a paper, turning data into working analysis code, and drafting and formatting the write-up. At each step we run a real research task with tools that are free or cheap, and show where each one helps, where it goes wrong, and what it costs. Participants should leave knowing which tools they can start using this week, and how to fit them into the way they already work.

### Session 7 (November 24, 2026): AI Past the Basics

**Wide-view** | [Materials](Workshops/Fall-2026/2026-11-24_AI_Past_the_Basics/)

Everyone knows how to open a chat window and ask a question. Fewer people know why the same tool can give a sharp answer one day and a careless one the next. In this workshop we look at how these models behave in practice, from long conversations that quietly get worse to a tendency to agree with whoever is asking, and at simple habits that make their answers more reliable. We then go through a handful of named techniques you can apply yourself, such as asking several times and taking the majority, combining specialised agents into one answer, and having one model review another. Participants should leave with practical ways to get better and more trustworthy results from the tools they already use.

### Session 8 (December 8, 2026): AI Quick Productivity Wins

**Wide-view** | [Materials](Workshops/Fall-2026/2026-12-08_AI_Quick_Productivity_Wins/)

To close the semester, we take a lighter look at how AI can quietly take care of small, repetitive things in your day-to-day life, at work and outside it. Many of these take little effort to set up and keep paying off for months. We share a few examples from our own routines, such as an assistant that drafts in your own style, a weekly roundup of new papers and deadlines, a personal library built from saved links, and a helper that keeps a website and CV current, and we talk through what to keep an eye on along the way, from privacy to recording consent. No prior experience is needed. Participants should leave with ideas for what they might hand over in their own lives, and templates to get started.

*More sessions to be announced.*

---

## How this repository is organised

Each workshop is a self-contained folder:

```
Workshops/<Season-Year>/<YYYY-MM-DD>_<Workshop_Name>/
├── README.md                   # what the session covered
├── slides/
│   └── workshop_slides.pdf     # compiled slides
├── demos/                      # data, scripts, prompts and codebooks used live
├── dry_run_output.md           # pre-generated demo output, in case a live demo fails
└── SOURCE.md                   # where to get external data not tracked here
```

Not every session has every file. Wide-view sessions carry no `demos/`.

---

## Past seasons

- **[Spring 2026](Previous-Workshops/Spring-2026/)** — the first season. Eight sessions from January to April 2026, covering coding assistants, specialised research tools, teaching and learning, qualitative work, science case studies, running models locally, and a year-in-review.

---

## Resources

- [D-Lab](https://dlab.berkeley.edu/)
- [Gemini](https://gemini.google.com/) (Free for Berkeley accounts!)

---

## About the UC Berkeley D-Lab

D-Lab works with Berkeley faculty, research staff, and students to advance data-intensive social science and humanities research. Our goal at D-Lab is to provide practical training, staff support, resources, and space to enable you to use AI tools for your own research applications.

Visit the [D-Lab homepage](https://dlab.berkeley.edu/) to learn more about us.

## Contributors

* Bruno Cittolin Smaniotto
* Tom van Nuenen
