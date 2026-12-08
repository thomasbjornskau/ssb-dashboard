# Part D – How do we make a dashboard in practice?

## About this guide

This guide is for those who will build a dashboard. It follows the five steps of the prototype loop from guide C (figure C2): clarify, sketch, build a prototype, test, launch and learn. Each chapter says what is to be done, what must be finished before the next step, and where AI assistants can help.

The guide does not repeat what is said elsewhere:

- Guide A explains what a dashboard is, the four types and the five questions that decide whether a dashboard is the right solution.

- Guide B and appendix B1 are about what makes a dashboard good: the user, the layout, the chart types and the text layer.

- Guide C describes roles, way of working, choice of tools and maintenance.

- Guide E is a simplified approach for communication dashboards on ssb.no.

Use the guide as a checklist alongside the work. The templates are collected in appendix D1.

<figure class="figur" id="figure-d1" markdown="span">
  [![Five steps, five deliverables. Each step is done when you have one specific thing in hand, and it has been approved Clarify](figures/D1.svg){ loading=lazy }](figures/D1.svg){ title="Open the figure at full size" }
  <figcaption>Figure D1. Five steps, five deliverables · <a href="figures/D1.svg" download>Download SVG</a></figcaption>
</figure>

*The example: earnings*

Throughout the guide we follow one example, an exploratory dashboard on earnings. The example was made for the guide and does not describe an actual project, but it builds on a real table in StatBank: 11421 Monthly earnings by age, sex, working hours, sector and industry, covering the years 2015–2025.

The starting point is this: the statisticians in the subject-matter division for wage statistics regularly get questions about pay differences between women and men, and they want to see more quickly where the differences are large and what they are related to. The table has the answers, but it has many dimensions, and searching it one selection box at a time is heavy going.

*The example appears in boxes marked Earnings in each chapter.*

## 1 Clarify

The aim of this step is one page that owner and developer agree on. It rarely takes more than a day, and that is the day that saves most time later.

**Five questions and one sentence**

Start with the five questions in guide A: Who is the user? What task should the dashboard solve? Are the data ready? Who owns it? Is a dashboard the right form? If the answer to the last one is no, the clarification is still a success.

Then write the user task in one sentence. If you cannot, the dashboard is not clarified yet. A sentence like “give an overview of earnings” is too vague. A good sentence has a verb that describes what the user actually does: find, compare, discover, keep track of.

**The user story**

An ordinary user story has the form As a \[role\] I want to \[do something\] so that \[I achieve something\]. For dashboards with statistics we need more, because the choice of data and views must be steered by the story. The template we use has seven parts:

| Part             | Question                                                        |
|------------------|-----------------------------------------------------------------|
| Role             | Who is the user?                                                |
| Task             | What does the user want to do?                                  |
| Goal             | Why, and what happens next?                                     |
| Statistical measure | Which figures are to be shown, and in which unit?            |
| Characteristics  | Which groups are the figures to be broken down by?              |
| Purpose          | Which of the nine purposes in appendix B1 should the views support? |
| Source and filters | Which tables, and what should the user be able to select?     |

The last three parts are what set the template apart from an ordinary user story. They force choices that would otherwise be made at random during the build. Figure D2 shows how each part of the story becomes an element on the layout.

<figure class="figur" id="figure-d2" markdown="span">
  [![From user story to dashboard. Each part of the user story determines an element on the layout Earnings gaps between women and men](figures/D2.svg){ loading=lazy }](figures/D2.svg){ title="Open the figure at full size" }
  <figcaption>Figure D2. From user story to dashboard · <a href="figures/D2.svg" download>Download SVG</a></figcaption>
</figure>

*Earnings. The user story became:*

As a statistician in wage statistics I want to find where the pay difference between women and men is largest, and whether it is related to age, sector or working hours, so that I can answer questions quickly and precisely and find patterns that should be looked into further.

- Statistical measure: monthly earnings in NOK, both median and mean, and women's earnings as a percentage of men's.

- Characteristics: sex, age, sector, working hours and industry.

- Purpose: comparison (appendix B1, chapter 2), change over time (chapter 1) and distribution (chapter 4).

- Source and filters: table 11421. The user selects year, sector, working hours and industry.

The owner is the head of division. The developer is a statistician in the division. Two colleagues are the user voice. The type is exploratory, and the dashboard is for internal use only.

**Deliverable**

The clarification page (template in appendix D1): the user task in one sentence, the user story, type, owner, developer, user voice and data sources. The owner approves the page before the next step.

AI can help by suggesting several phrasings of the user task and asking checking questions about the user story. Ask the assistant to find what is unclear or contradictory. The choice of user task is the owner's.

## 2 Sketch

The aim of this step is two or three simple sketches of the layout, and a choice between them. It takes a few hours.

**From story to layout**

Work in this order:

1.  Purpose gives chart type. Each purpose in the user story points to a few chart types in appendix B1. Choose one per view.

2.  The basic template gives placement. Use the basic template in guide B: title and lead text at the top, selections, key figures, one main view and a few supporting views.

3.  Decide the default view. What does the user see before they have clicked anything? The default view is the single most important choice in a dashboard, because most people never change it (guide B, chapter 1).

4.  Make variants. Two or three sketches that differ on an essential point, for example which view is the main view. Variants that differ only in colour give no new insight.

Sketch on paper, on a whiteboard or with AI. What matters is that the sketches are quick to make and easy to discard.

*Earnings. Three variants:*

- A has a time series of women's earnings as a percentage of men's as its main view, with industry as a filter.

- B has a ranked list of industries by pay difference as its main view, with age and change over time as supporting views.

- C has a grid of small charts, one per sector.

The owner chose B, because the question that comes up most often is “where is the difference largest?”. From A she kept the time series as a supporting view. The default view is the latest year, all sectors, full-time employees and median.

**Deliverable**

The chosen sketch, with the default view described in one sentence.

AI can help by making variants from the user story, and by drawing them quickly as simple HTML pages or images. Give the assistant the user story, the basic template and the chart standard. Ask for variants that differ in structure, and ask for a rationale for each.

## 3 Build a prototype

The aim of this step is a working version with real, published figures that users can click in. It takes one to two weeks.

**Data before interaction**

The most common false start is to begin with the buttons. Begin with the data, and understand the structure before you build anything that depends on it:

- Fetch the table and read the metadata. Which variables exist, which codes, which years and which units? What is defined as what?

- Look for mixed levels. Many tables have totals and subgroups in the same list. If you show all the values at once, aggregates are compared with details, or figures are counted twice.

- Look for missing values. Small groups are often suppressed or missing. Decide how the dashboard will show them, and never show them as zero.

- Look for breaks. Changes in definitions, code lists or method can make years non-comparable. Ask the specialists if in doubt.

- Fetch only what you need. Build the query from the user story, not from the whole table.

<figure class="figur" id="figure-d3" markdown="span">
  [![From table to view. Data before interaction, and a check at each step](figures/D3.svg){ loading=lazy }](figures/D3.svg){ title="Open the figure at full size" }
  <figcaption>Figure D3. From table to view · <a href="figures/D3.svg" download>Download SVG</a></figcaption>
</figure>

*Earnings.*

Table 11421 has 125 industry codes where main sections and subgroups are mixed, for example both “Manufacturing” and the individual manufacturing groups. The prototype therefore uses the code list for industry section in the main view and lets the user drill down to industry group. The table has six statistical measures. The user story needs the median, the mean and the lower and upper quartiles. The number of jobs was also included, so that the dashboard can show how few people a figure is based on. The developer asked the specialists how monthly earnings for part-time employees are calculated before adding working hours as a filter.

**Check every figure**

Every figure in the prototype must be traceable back to the table. This applies especially when AI has written the code:

- Compare three to five random figures in the dashboard with StatBank.

- Check totals, shares and derived quantities by hand for at least one combination of selections.

- Check units and rounding: NOK or NOK thousand, per cent or percentage points.

- Check that missing values are shown as missing.

Write down what has been checked. The list goes on to the subject-matter review in step 4.

**The text layer**

Title, lead text, help texts, explanations and source references are written now, not at the end (guide B). A prototype without text gets tested as a different prototype from the one that is launched.

*Earnings.*

The lead text says what the pay difference is measured as, and that the difference is not adjusted for occupation or education. The latter was the first thing the specialists asked about.

**The tool**

Use whichever tool gives you a clickable prototype fastest (guide C, chapter 4). But clarify now whether the prototype is to be rebuilt before launch. For an exploratory dashboard, code on the data platform is the first choice.

AI can help by writing code for the query, the data transformation and the views, and with drafts of the text layer. Give the assistant the table's metadata, the user story and the chosen sketch. Ask for code that is easy to read, and for a list of assumptions the assistant has made. The rules in guide C always apply: only published or synthetic data in AI tools, and every figure is checked against the source.

**Deliverable**

A prototype that users can click in, with published figures, text layer and a list of what has been checked.

## 4 Test

The aim of this step is a list of changes and a decision: a new round, launch or stop. It takes a few days. The test has two equally important parts: user testing and subject-matter review.

**User testing**

Three to five users are enough to find the biggest problems. More users largely find the same problems again.

Prepare. Write three to five tasks for the user to solve with the dashboard. The tasks should come from the user story and have a correct answer that you know in advance. Do not describe how they are to be solved.

Carry out. One user at a time, 20–30 minutes. Ask the user to think aloud. Do not help, and do not explain. If the user gets stuck, note where and why. That is the most important finding.

Look for:

- Does the user find the answer, and is the answer correct?

- What does the user look at first? Is it the main view?

- Which selections does the user try, and which do they miss?

- What does the user misread? Misinterpretation is more serious than time spent.

- What does the user ask for that does not exist?

Write the list of changes the same day. Sort by severity: misinterpretation first, then what stops the user, and last what is merely cumbersome.

<figure class="figur" id="figure-d4" markdown="span">
  [![What to look for in a user test. Observe what the user does, and sort the findings by severity](figures/D4.svg){ loading=lazy }](figures/D4.svg){ title="Open the figure at full size" }
  <figcaption>Figure D4. What to look for in a user test · <a href="figures/D4.svg" download>Download SVG</a></figcaption>
</figure>

*Earnings.*

The tasks included: “Find the industry section where women's median monthly earnings are lowest as a percentage of men's” and “Has the difference in the public sector narrowed since 2015?”. Both test users found the first. One of them read the time series as NOK rather than per cent, because the axis title was too small. Neither noticed that the median could be switched to the mean.

**Subject-matter review**

The specialists check that the dashboard is correct. It is a fixed step, and it often takes longer than the build. Make it easy to say yes:

- Send a link to the prototype, the list of what has already been checked, and a short checklist (appendix D1).

- Ask for an answer by a specific date.

- Ask concrete questions: Are the definitions correct? Are there figures that should not be shown together? Are caveats missing?

- Write down the answers and what has been changed.

**Universal design**

Internal dashboards should also be usable by everyone. At the very least, check that the colours work for people with colour vision deficiency, that the contrast is sufficient, that the dashboard can be used with a keyboard, and that the figures are available as a table or download.

**The decision**

The owner goes through the list of changes and the answers from the review and chooses one of three:

- A new round through steps 3 and 4, with the changes.

- Launch when the most important changes have been made and the specialists have approved.

- Stop if the test shows that a dashboard is not the right solution. That is a good result (guide C, chapter 3).

AI can help by making test tasks from the user story, going through the prototype against the checklist in guide B, and sorting notes from the tests. The test itself must be done with people.

*Earnings.*

After two rounds the specialists approved the views. The caveat about occupation and education was moved from the lead text to the main view, where it was visible when users needed it.

<figure class="figur" id="figure-d5" markdown="span">
  [![The decision points. Five places where someone must say yes before the work moves on](figures/D5.svg){ loading=lazy }](figures/D5.svg){ title="Open the figure at full size" }
  <figcaption>Figure D5. The decision points · <a href="figures/D5.svg" download>Download SVG</a></figcaption>
</figure>

## 5 Launch and learn

The aim of this step is a dashboard in use, with an owner, a dashboard card and a plan for review.

**From prototype to production**

A dashboard that is to last must live in a tool SSB supports, with version control, documentation and a maintainer (guide C, chapter 4). If the prototype was made in something else, rebuild it now. Check that:

- the code is in a repository with version control

- the data are fetched automatically and not from a file in one person's area

- someone other than the developer can update and fix the dashboard

- the dashboard has access control if it shows unpublished figures

- published dashboards are updated at the same time as the statistics, not before

<figure class="figur" id="figure-d6" markdown="span">
  [![The gate from prototype to operation. A prototype can be made in anything. A dashboard that is meant to last must go through the gate Prototype](figures/D6.svg){ loading=lazy }](figures/D6.svg){ title="Open the figure at full size" }
  <figcaption>Figure D6. The gate from prototype to operation · <a href="figures/D6.svg" download>Download SVG</a></figcaption>
</figure>

**The dashboard card**

Fill in the dashboard card before launch (guide C, chapter 5, figure C4). Without a card and an owner, no dashboard is launched.

**Launch small**

Launch first for a small group. Say clearly what the dashboard is for, and who can answer questions. Give users a simple way to report errors.

**Follow the use**

Follow whether and how the dashboard is used: number of users, which selections are used, and which questions come in. Do the first review after six months, not after a year. That is when it is easiest to change course.

*Earnings.*

The dashboard was launched for the division and for the communication department, which often gets questions about earnings from the media. At the review after six months, it turned out that the industry groups were hardly used, while many wanted to see the pay difference by single year of age. The first was removed and the second added in the next round.

## Appendix D1 Templates

The templates are a starting point and can be adapted. They form part of the starter kit proposed in guide C, chapter 6.

**Clarification page**

| Field                | Content                                                |
|----------------------|--------------------------------------------------------|
| Name of the dashboard |                                                       |
| User task            | One sentence                                           |
| User story           | See template below                                     |
| Type                 | Monitoring, reporting, exploratory or communication    |
| Owner                | Division and named person                              |
| Developer            |                                                        |
| User voice           | One to three people from the target group              |
| Data sources         | Tables, APIs or datasets                               |
| Published            | Internally, in a production system or on ssb.no        |
| Approved by owner    | Date                                                   |

**User story**

*As a \[role\] I want to \[task\] so that \[goal\].*

| Part                | Content                                         |
|---------------------|-------------------------------------------------|
| Statistical measure | Which figures, in which unit                    |
| Characteristics     | Which groups the figures are broken down by     |
| Purpose             | From appendix B1                                |
| Source              | Table number or dataset                         |
| Filters             | What the user can select                        |
| Default view        | What the user sees before selecting anything    |

**Test plan**

| Field           | Content                                                           |
|-----------------|-------------------------------------------------------------------|
| Test users      | Three to five, with role                                          |
| Tasks           | Three to five, with correct answer                                |
| Procedure       | One at a time, 20–30 minutes, think aloud                         |
| Notes           | Where the user stops, what is misread, what is asked for          |
| List of changes | Sorted: misinterpretation, stops the user, cumbersome             |

**Checklist for subject-matter review**

- Are the definitions and concepts correct?

- Do the figures match the source? (See the list of what the developer has checked.)

- Are there figures or groups that should not be compared?

- Are missing and suppressed values shown correctly?

- Are there breaks in the time series that must be explained?

- Are caveats or explanations missing?

- Is the interpretation in titles and texts professionally sound?

**Dashboard card**

See guide C, chapter 5.
