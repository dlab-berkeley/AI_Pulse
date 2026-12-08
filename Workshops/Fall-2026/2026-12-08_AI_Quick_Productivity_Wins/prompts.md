# Prompts: AI Quick Productivity Wins (Session 8)

Templates for the six examples in the slides. A chat tool does not remember last week unless you give it the context again, so several prompts ask you to paste or attach the current note, page or CV.

What each example needs from your tool: examples 1, 3 and 6 need only a chat; the news report needs scheduling (or a weekly run by hand); the to-do list and the CV need a connector to your mail and calendar; the GitHub route needs a coding agent with access to the site's files. Text in square brackets is yours to fill in. The prompts are a starting point: the idea behind each example is the part to keep, and it will take a different form in your own work.

## 1. A copy editor that knows your style

Build the rules once:

> Here are [three to five] [papers / slide decks / emails] that I wrote on my own. Write down the rules my writing follows: structure, tone, formatting, and words I avoid, as a numbered list I can save. Ask me about anything unclear.

Then add what you try to avoid but tend to do anyway:

> Add these to my rules as things to catch: [sentences that run too long / one favorite word on every page / hedging every claim]. When you edit, flag each one you find.

Use them on a new document:

> Edit the attached [document] following my rules below. Group your changes by rule, with one example of each. Do not change the argument.
>
> [paste your rules]

Test the rules before you rely on them:

> Here is a document I already edited by hand, in its original version, and my rules below. Edit it following the rules only. I will compare your edits with mine.

When it gets something wrong, fix the rules rather than the text:

> You changed [X] to [Y]. My rules prefer [X]. Add a rule that would have prevented this, worded so it applies to other documents too.

Save the rules where your tool keeps standing instructions: paste them at the start of a chat, keep them in a project or custom assistant, or keep them in a file the tool reads, such as AGENTS.md or style_guide.md. Use texts you wrote alone: a coauthored paper also teaches it your coauthor's habits.

What a rules file can look like:

- Papers: avoid gerunds, and do not start a sentence with a verb.
- Papers: no first person singular; write "we", even as the sole author.
- Papers: report effect sizes with confidence intervals, not only stars.
- Slides: one line per bullet, no bold, no dashes.
- Slides: never split a slide into columns or mini pages.
- Plots: label both axes with units; the caption, not the figure, carries the title.
- Emails: the request goes in the first line, the background after it.

## 2. A news organizer

The weekly report (on a schedule if your tool has one, otherwise run it by hand each Monday):

> Check the sites listed below for anything dated in the last seven days, and sort the items by fit with my interests, also below. Write a short summary of at most 15 items on [your main topics, for example conformal prediction, e-values, error attribution]. Then list up to 30 other items, one line each, and give a count of the rest. Each item needs a title, a date and a working link: drop any item whose link does not open, and name any site you could not open.
>
> Sites: [an arXiv category, journal contents pages, a society's calls page, a lab's blog; a historian might list H-Net calls, two journals and an archive's blog]
>
> Interests: [paste your interests note]

Keep the interests note current:

> Here are my interests note and last week's report: [paste both]. I read [items] and skipped [items]. Update the note: more of what I read, less of what I keep skipping. Show me the changes, then the full new note.

A scheduled run starts a fresh chat each week, so your taste lives in this note, not in the tool's memory.

## 3. From notes to tasks and ideas

These prompts assume the notes are in a project or notebook the tool can see; otherwise paste them in.

After a meeting:

> Here are my notes from today's meeting. List the tasks, with owner and deadline, and the ideas worth keeping, tagged by project. Use only these tags: [list]. Where the notes do not say, write: not stated.

From a voice memo:

> Here is the transcript of a voice memo I recorded on [date]. Turn it into a short note: the idea in two sentences, any task with its deadline, and a tag from my list: [list].

Once a week:

> Here are this week's notes. List what is still open: tasks without an owner or a deadline, and ideas nobody has followed up. Tell me about any note that fits none of my tags.

Catching up on years of backlog (once):

> Here is a batch of old notes, short LaTeX drafts and exported bookmarks. Make one short note per idea, tagged by project, and name the file each came from. For bookmarks, use the title only and mark the paper as unread. List any file you could not read.

Chat tools cap the number of files per upload, so work in batches, or use a desktop agent that can read a folder. Old notes can hold student names or human-subjects data: check the data level before uploading.

To recall:

> From my notes, what did we decide about [topic], and when? Quote the note and give its date. If the notes do not say, say so.

Recording a private meeting in California needs everyone's consent: ask at the start. Education records are P3 data at Berkeley: notes naming students need a UC-licensed tool, signed in through CalNet. Licensed to P3: Gemini, NotebookLM and Zoom AI Companion; Copilot only to P2.

## 4. A CV and website that stay current

The weekly proposal (read-only access to the inbox; run it on a schedule, or by hand each week):

> Look through my emails from the last seven days for news about my work: papers accepted, talks, grants, awards, new students. Ignore papers still under review and invitations I declined, and skip anything already in the attached CV. List the changes you propose to my CV and website, quoting the email behind each. Publish nothing yourself.

If your website lives on GitHub, it makes the change and you review it. This needs a coding agent with access to the repository, and the main branch protected, so that only your merge publishes:

> My website is in this GitHub repository: [link]. For each change I approved below, edit the files on a new branch and open a pull request. Describe each change in plain words. Do not merge.
>
> [approved changes]

Before merging:

> Show me how the edited page will look, so I can check it before I merge.

A plain HTML page previews as it will look; a Jekyll or Hugo site needs to be built first.

Before giving any AI tool your inbox: turn off the connector's send and delete permissions (or forward only the news to a dedicated address), remember that an email can carry hidden instructions to the AI, check who sent any email a proposal quotes, and follow Berkeley's guidance (a dedicated account for automations; UC-licensed tools for anything above P1).

## 5. A script for every chore

> I need to [rename / merge / clean / convert] the files in [folder]. Here are three examples of how they look now and how they should look: [examples]. Write a script that does this. Work on a copy, and first do a dry run that lists every change without making it.

For example:

> These PDF files are named by download date. Write a script that finds each one's DOI, looks up author, year and title, and proposes new names. Where there is no DOI, fall back to the arXiv number, then to the title on the first page. List any file it cannot read, and change nothing until I approve.

The lookup needs internet access. Some chat tools run code in a sandbox without it: in that case, run the script on your own computer.

## 6. A to-do list that knows your week

The morning brief (run it each morning, or on a schedule):

> Here are my to-do list, my calendar for this week and today's emails. Propose what to mark done or move, and add new tasks with deadlines; quote the email behind each change. Then tell me what to focus on today and why.

When a gap opens:

> I have an extra 30 minutes before my next meeting. From my list, what can I finish or move forward in that time?

Feedback on where the week went:

> Here is my list as it stood on Monday and as it stands now. What moved, what keeps slipping, and what should I drop or hand over?

Keep one list where your tool can read it (a file, a note, or a project), and give each task what a person would need: its deadline, who is waiting on it, and roughly how long it takes. Connect calendar and mail read-only where your tool allows it; otherwise paste the week's calendar and a few emails. The inbox cautions under example 4 apply here too.

The same idea for a team, a shared project tracker: ask Claude for the page as an artifact and share its link with the team, so everyone opens the same page. Claude is not among Berkeley's licensed tools, so keep the page to public (P1) details. A sample tracker: https://claude.ai/artifact/63CZWpJfmH8MFHiv8LpdFp

A first version from what you have:

> From the email thread below, build a first version of a project page as an artifact I can share by link: each task, who is responsible, what it is waiting on, and its deadline. Write "not stated" where the thread does not say.

Each week:

> Here is the current project page and this week's updates from the team: [paste or link both]. For each update, propose the change to the page and quote the update behind it. Apply only the changes I confirm.

Who is waiting on whom:

> From the project page below, list every task that is blocked, who it waits on, and how long it has waited. [paste or link the page]
