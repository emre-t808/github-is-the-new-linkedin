# GitHub is the New LinkedIn

*December 2026 · Emre Tuncbilek*

LinkedIn is where you describe the work you have done. GitHub is where you share and prove it.

Up until now, that split made sense. Developers worked on shared code, and shared code needed a place to live where versions could be tracked and bugs could be rolled back. Everyone else had slides, spreadsheets, PDFs and emails. Those stayed locked inside laptops and company drives, and when multiple people had to work on the same document, it got messy. Web-based productivity suites solved the synchronisation problem and race conditions but didn't break the silos. We all describe our titles and what we do on LinkedIn, but nothing shows cadence or patterns of work.

That arrangement is quietly breaking down.

The shift is happening because the two things LinkedIn used to sell (a polished description of your competence, and a record of your job titles) are losing signal fast, while the kind of work everyone does is starting to look a lot more like writing and maintaining shared systems.

If you are not an engineer, the smartest career move you can make right now is starting a second brain on a private GitHub repo, or in shared version-controlled spaces with your team, while publishing your ideas and contributing to your professional community. That applies to strategists, operators, finance leads, designers, and writers. Most of all, it applies to people working in HR, People & Culture, and recruitment.

## Why the résumé stopped carrying signal

LinkedIn worked for a long time because sounding competent used to take real effort. Writing a clear job summary took thought. Publishing a thoughtful post twice a month meant you probably cared about your craft. Even a tidy CV acted as a mild filter for patience and judgement.

Large language models erased that cost almost overnight. Today a person can paste a job description into a chat window and receive a spotless CV, a sharp LinkedIn bio, and a month of confident thought-leadership posts before lunch. Nobody is lying, necessarily. It is just that the floor rose so high that claims stopped separating people.

When the cost of writing a claim falls toward zero, readers start looking for proof that cannot be typed into a prompt in thirty seconds.

GitHub happens to hold a surprisingly honest version of that proof. On GitHub, your profile shows what you actually built, edited, documented, and maintained over time. More importantly, it shows your commits and your accepted contributions. Anyone can start a hundred empty drafts on their own laptop. A commit that lands inside a shared repository, or a pull request that a maintainer reviews and merges, is a different thing altogether. Someone looked at your work, checked your reasoning, and decided it made the project better.

That is a much harder signal to fake than a bullet point that reads "spearheaded stakeholder alignment".

There is also something refreshing about the honesty of a GitHub history. It rewards steady, useful work instead of noise, selfies, or breathless announcements about being humbled and thrilled. You can see whether a person fixes small broken things, writes clear explanations, responds calmly to feedback, and finishes what they start.

These days LinkedIn seems to be flooded with polished claims, whereas on GitHub a trail of accepted work is quietly persuasive. It's a bit ironic that both LinkedIn and GitHub are owned by Microsoft. Should they just merge both?

## Moving your second brain out of private silos

Most thoughtful knowledge workers already keep a second brain. Usually it lives in a note app, a tangle of cloud folders, or dozens of browser tabs they promise to read on Sunday.

Those private systems help, up to a point. The trouble is that they are trapped in two ways. First, they often belong to a vendor's format, so your thinking sits inside a proprietary box that is awkward to move or share. Second, they are invisible. You spend years refining mental models, collecting research notes, testing checklists, and writing templates, yet none of that compounds outside your own screen.

Moving your second brain into plain-text Markdown files in a GitHub repository changes three things at once.

First, you own it. Markdown is just readable text with light formatting. It will still open cleanly in thirty years, regardless of which note app wins or folds next.

Second, AI tools can actually work with it. Chatting with an AI model inside a blank window forces you to explain your context from scratch every morning. A repository of structured notes, research briefs, and decision logs acts as durable context. Modern AI tools and coding agents read local repositories far better than they read scattered PDFs or locked SaaS pages. Your second brain stops being an archive you forget to search and becomes a thinking partner that knows what you already figured out.

Third, you can choose what to open. Sensitive thinking stays in a private repository. Non-confidential frameworks, reading syntheses, checklists, and guides can sit in public repositories as open-source knowledge projects.

When you publish a practical onboarding guide, a hiring rubric, or a well-researched market map on GitHub, two good things happen. Strangers can borrow it, improve it, and send back fixes you missed. And you can contribute to other people's open-source knowledge or software projects without asking permission from a committee first. Your professional identity stops being a list of employers who hired you and becomes a body of work you helped build.

## What version control does to a team

At this point, most non-technical readers quietly think: "That sounds nice for solo notes, but my job is messy and collaborative. We are not shipping code."

That is exactly why version control helps.

If you have never used Git, the core idea takes one minute to learn. Imagine keeping every important team document in one shared library where every change is recorded with the author, the date, and a short note explaining why it changed. When someone wants to improve a document, they do not quietly overwrite the live version and hope nobody panics. They open a separate draft copy (a branch), make their edits, and submit a proposal (a pull request). Colleagues review only the lines that changed, leave comments right beside the sentence in question, and merge the update once it makes sense.

Compare that to how most companies handle standard operating procedures today.

In a typical organisation, the real SOP lives nowhere in particular. There is a two-year-old page on the company wiki, a slightly newer slide deck from an all-hands, a PDF named `Hiring_Process_v7_FINAL_updated.pdf`, and the actual rule that someone posted in Slack four months ago. Nobody knows which version wins, who changed the approval step, or why a clause was removed last spring. So teams call an alignment meeting to re-decide a question they already solved.

Version control ends that slow leak of institutional memory.

Put your interdepartmental SOPs, handbooks, checklists, and operating decisions into one centralised repository. Finance, Legal, Operations, and People can all work from the same source of truth. Legal can review a single paragraph in a hiring policy without emailing back a redlined Word attachment. Finance can update an expense threshold in a pull request and tag the operations lead for a quick check. Every decision leaves a clean, searchable trail.

There is an added bonus in the age of AI. When teams point internal AI assistants at messy wikis full of contradicting drafts, the assistant repeats outdated rules with complete confidence. When those tools read a single version-controlled repository, they read the exact state of how the company works today.

## Conway's Law in the age of AI

So far this might sound like a story about tidy filing habits. It is much bigger than that.

In April 1968, a programmer named Melvin Conway published a paper in *Datamation* called "How Do Committees Invent?" [1]. Inside it sat a sentence that engineers have quoted ever since:

> "Organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations."

Conway noticed something simple and stubborn. If four separate teams are asked to build a compiler, they will build a four-pass compiler. The finished product quietly mirrors the org chart, including every boundary, hand-off, and misunderstanding between departments.

For decades, companies treated strict division of labour as a feature. HR wrote HR policies. Legal reviewed risk at the end. Finance guarded budgets in spreadsheets. Product wrote specs. Engineering built them. Moving work across those walls was slow, but everyone moved at roughly the same human speed, so the friction felt normal.

AI breaks that equilibrium completely.

AI makes individual **outputs** absurdly cheap. Every isolated department can now generate twice as many reports, three times as many slide decks, ten times as many policy drafts, and endless status summaries before Tuesday afternoon. When teams stay siloed and adopt AI independently, Conway's Law does not disappear. It speeds up. You end up with more disconnected documents, faster hand-off queues, and departments politely burying one another in plausible-looking prose.

Outputs soar. Outcomes stay stuck.

Real **outcomes** (a new hire who actually ramps well, a product decision customers love, a policy people understand and follow) rarely live inside one department's box. They happen at the seams where expertise overlaps.

That is why the age of AI pushes us toward the inverse of Conway's Law. Instead of locking specialists in separate rooms with separate tools, smart teams unify their expertise, thinking power, and ideas around the outcome itself. A shared, version-controlled repository makes that practical without drowning everyone in meetings.

When a recruiter, a hiring manager, a finance partner, and an engineer all think inside the same living space, reading the same context and reviewing each other's pull requests directly, the boundaries soften. Ideas collide earlier. Errors get caught while they are still three lines of Markdown instead of a quarter of wasted effort. Teams start solving problems in combinations that a traditional org chart never gave them room to notice.

## Why People, Culture and Recruiting should move first

If you tell most leaders that their company should run on GitHub, they assume Engineering will go first, Product will follow a year later, and HR will show up last, reluctantly, when someone retires the intranet.

I think that order is backwards.

As a people and culture leader who builds, I believe HR, People & Culture, and recruitment teams have the most to gain by moving early, because Conway's Law runs right through our work. We do not just enforce rules on the sidelines. We shape who joins the company, how roles are defined, how teams communicate, what gets recognised, and how knowledge flows when people join or move between functions.

Start with recruiting.

Right now, many recruiters spend their days searching LinkedIn keywords and skimming AI-polished CVs that all sound curiously alike. It is exhausting for candidates and low-signal for hiring managers. Learning to read a GitHub profile widens the lens immediately. You do not need to grade code syntax to learn something valuable from a person's repositories. You can look at how they structure an idea, whether their notes are clear enough for a newcomer to follow, how they handle feedback inside a pull request, and where their contributions were accepted by peers. Those habits predict everyday collaboration far better than a list of buzzwords under "Skills".

Now look at HR and People & Culture.

Almost everything a People team produces is living knowledge infrastructure: onboarding paths, interview scorecards, levelling frameworks, manager handbooks, remote-work guides, and learning programmes. For years, those assets have been treated as static documents hidden inside internal portals that nobody likes editing.

When you move them into version control, the whole relationship between HR and the rest of the company changes. A manager who spots a confusing step in onboarding does not drop a vague complaint in a hallway chat; they propose a clearer wording in a pull request. Legal reviews compliance edits line by line with full history. Finance checks headcount guidelines in the open. People stops being the department that defends outdated PDFs and starts being the team that curates how the whole organisation thinks and operates together.

And for non-confidential frameworks (how you structure an interview loop, how you run a fair review cycle, how you onboard across time zones), consider publishing them openly. Open-source knowledge projects built by People practitioners raise the floor for the whole field. You also learn twice as fast when other sharp operators can inspect your draft and send back a better version.

## How to start without becoming a programmer

The biggest barrier to GitHub is not difficulty. It is vocabulary. Words like "repo", "branch", "commit", and "diff" sound intimidating if you have spent your career in Google Docs and spreadsheets. Once you use them three times, they feel no stranger than "track changes" or "comment history".

You do not even need to open a terminal to begin. GitHub's web interface lets you create folders, write Markdown, propose edits, and review pull requests directly in your browser.

If you want a practical way to start this month, keep it small:

1. **Set up your profile README.** Create a GitHub account and write a short, honest page introducing what you care about, what you are exploring, and how you think. Skip the corporate adjectives.
2. **Move one living piece of your second brain.** Pick a single guide, reading map, checklist, or framework you already keep updating. Save it as clean Markdown files in one repository. Keep private work private; publish only what is safe to share.
3. **Earn one accepted contribution.** Find a public documentation repo, a curated reading list, or an open-source knowledge project you respect. Fix a broken link, clarify an unclear paragraph, or add a useful example via a pull request [2]. Notice how it feels when someone reviews and merges your thought.
4. **Run one thirty-day team pilot.** If you work in People, HR, or Operations, pick one cross-functional SOP (such as onboarding a new starter) and maintain it in a private company repository with one partner team for thirty days [3]. Review every change through pull requests and skip the monthly alignment meeting.

## The quiet shift

LinkedIn is not going to disappear next Tuesday. Printed résumés did not vanish the morning LinkedIn launched either. Over time, LinkedIn will simply settle into what it is actually good at: a searchable directory of names, roles, and who knows whom.

Meanwhile, the real reputation of thoughtful knowledge workers will move somewhere quieter and more durable. It will live where the work lives, where reasoning stays visible across revisions, and where accepted contributions prove that you can think clearly alongside other people.

The tools of software engineering are no longer just for software. They are becoming the basic plumbing for turning scattered expertise into shared outcomes. You do not need to wait for permission from IT, or wait until everyone else figures it out first. Open a repository, write down one thing you have learned, and improve it with someone who thinks differently than you do.

If you are building a second brain or moving your team's knowledge into GitHub, especially in People, Culture, or recruiting, I would love to see what you are working on.

---

*Emre Tuncbilek is a people and culture leader who builds, based in London, United Kingdom. Read the canonical web edition at [emretuncbilek.com](https://emretuncbilek.com/writing/github-is-the-new-linkedin), or find him on [GitHub](https://github.com/emre-t808) and [LinkedIn](https://www.linkedin.com/in/emretuncbilek).*

## Notes

1. Melvin E. Conway, "How Do Committees Invent?", *Datamation*, Vol. 14, No. 4 (April 1968), pp. 28-31. Conway's verbatim phrasing reads: *"Organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations."*
2. A **commit** is a saved snapshot of a change with a brief explanation of why it was made. A **branch** is a safe working copy where you draft edits without touching the live version. A **pull request** is a proposal asking peers to review those edits line by line and accept (merge) them into the main record.
3. Never place confidential employee data, personal records, payroll details, contracts, or sensitive company strategy in a public repository. Keep internal SOPs and company second brains in private repositories with proper access controls, and publish only genuinely non-confidential playbooks, templates, and general insights.

## Questions readers often ask

### Can non-technical knowledge workers use GitHub instead of LinkedIn?
Yes, though it works best alongside LinkedIn rather than as an overnight replacement. LinkedIn serves as a contact directory and job-title index, while GitHub acts as a verifiable portfolio where knowledge workers publish plain-text guides, research notes, frameworks, and accepted contributions.

### How do you build a second brain on GitHub?
Create a repository of plain-text Markdown files organised by topic or project, and keep personal or sensitive notes in a private repository. Because Markdown is portable and easy for AI tools to read, a GitHub second brain doubles as durable personal memory and structured context for AI assistants.

### How can HR and People teams use GitHub for SOPs and handbooks?
HR and People teams can store onboarding guides, interview rubrics, career frameworks, and policies as Markdown inside a private company repository. Updating a policy via a pull request lets Legal, Finance, and managers review exact line changes, preserve an audit trail, and keep internal AI assistants grounded in the latest approved version.

### What does Conway's Law mean for teams in the age of AI?
Conway's Law observes that organisations produce systems mirroring their own communication structures. Because AI makes departmental outputs (drafts, reports, slides) almost free, siloed teams simply generate disconnected outputs faster, whereas unifying expertise around a shared knowledge layer helps teams reach real outcomes together.

### Why do commits and accepted pull requests matter more than a résumé in the AI era?
AI tools can produce a polished résumé or LinkedIn summary in seconds, which lowers the signal of self-reported claims. Commits and merged pull requests provide peer-reviewed evidence of what a person actually built, improved, and contributed to a shared project over time.
