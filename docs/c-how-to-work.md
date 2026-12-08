# Part C – How should we work with dashboards at Statistics Norway?

## About this guide

Statistics Norway (SSB) has made dashboards for many years, but without a shared way of working. This guide therefore describes how we should work, not how we already do. The advice builds on best practice from other statistical offices and professional communities, adapted to SSB, and on our own experience.

To make it clear what is what, the advice is labelled:

- *In use:* practice we have today.

- *Recommended:* best practice we should adopt.

- *Proposal:* steps that require a decision before they can be introduced.

The guide is written for owners, managers and support functions, and for anyone starting a dashboard project. The four types of dashboard are described in guide A, the principles in guide B and the work step by step in guide D.

## 1 Roles

*Recommended.* A dashboard project needs four roles. In small projects one person can hold several of them, but all four must be covered.

- Owner. Holds the subject-matter responsibility and makes the decisions: what the dashboard should show, who it is for, and when it is good enough. The owner is also responsible for the data and their interpretation, and holds responsibility after launch.

- Developer. Builds the dashboard and makes the many small choices about data, views and interaction.

- User voice. One to three people from the target group who look at sketches and prototypes along the way. When the target group is the public, someone from the communication department can stand in.

- Support. Communication, IT, architecture and universal design. They give advice and set requirements, but do not make the subject-matter decisions.

Who fills the roles depends on the type of dashboard (figure C1):

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 22%" />
<col style="width: 18%" />
<col style="width: 16%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th></th>
<th><p>Monitoring</p></th>
<th><p>Reporting</p></th>
<th><p>Exploratory</p></th>
<th><p>Communication</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Owner</p></td>
<td><p>Whoever owns the production process or system</p></td>
<td><p>Head of the area</p></td>
<td><p>The subject-matter division</p></td>
<td><p>The subject-matter division</p></td>
</tr>
<tr class="even">
<td><p>Developer</p></td>
<td><p>Operations or development team</p></td>
<td><p>Analyst or controller</p></td>
<td><p>Statistician</p></td>
<td><p>Communicator or visualisation developer</p></td>
</tr>
<tr class="odd">
<td><p>User voice</p></td>
<td><p>The operations team itself</p></td>
<td><p>A couple of managers</p></td>
<td><p>The statisticians themselves</p></td>
<td><p>External users,<br />
or the communication department</p></td>
</tr>
<tr class="even">
<td><p>Support</p></td>
<td><p>Architecture</p></td>
<td><p>The BI team</p></td>
<td><p>IT and Dapla</p></td>
<td><p>Communication and universal design</p></td>
</tr>
</tbody>
</table>

<figure class="figur" id="figure-c1" markdown="span">
  [![Four roles in a dashboard project. Who fills the roles depends on the type of dashboard](figures/C1.svg){ loading=lazy }](figures/C1.svg){ title="Open the figure at full size" }
  <figcaption>Figure C1. Four roles in a dashboard project · <a href="figures/C1.svg" download>Download SVG</a></figcaption>
</figure>

One principle always applies to dashboards that are published: the subject-matter ownership lies with the statistics unit. The European Statistics Code of Practice requires statistics to be professionally independent and objective. Design and editorial packaging can never override the subject-matter content. When the communication department and the subject-matter specialists disagree on an interpretation or a view, the specialists decide.

## 2 Working together

Most projects benefit from ordinary advice on collaboration. Here are the five points of contact that are particular to dashboards.

**1 One sentence on the user task.** *Recommended.*

Before anything is drawn, the owner, developer and user voice agree on one sentence: who will use the dashboard, and what they should be able to find out. The sentence is the yardstick for all later choices (guide A, chapter 6, and guide B, chapter 1).

**2 The data structure before the interaction.** *Recommended.*

Which filters and which drill-down are possible is decided by the data, not by the design. If the data have no hierarchy from county to municipality, the user cannot drill down. Owner and developer go through the data structure together early on (guide B, chapter 4).

**3 An agreed default view.** *Recommended.*

What the dashboard shows when it opens is what most users see. The default view is therefore a subject-matter decision, not a technical detail, and the owner approves it.

**4 Subject-matter review of the views.** *Recommended.*

The specialists usually check the figures. In a dashboard they must also check the views: Can a filter produce a misleading combination? Can small groups produce figures that must not be published? Does the default sorting give a skewed picture? This review is a fixed step before launch.

**5 When requirements pull in different directions.** *Recommended.*

The communication department has requirements on the design profile, universal design and mobile. The specialists have requirements on precision and nuance. Most conflicts are resolved when both see a prototype. Those that are not, the owner decides, in line with the principle in chapter 1.

## 3 Way of working: rapid prototypes

*Recommended.* The best way to find out what a dashboard should be is to make it quickly and show it. Long requirements specifications before anyone has seen anything rarely give better dashboards. The work should run in short rounds where something visible is put on the table early (figure C2).

<figure class="figur" id="figure-c2" markdown="span">
  [![The prototype loop. Quickly to something visible, with AI as a drafting machine and people who decide](figures/C2.svg){ loading=lazy }](figures/C2.svg){ title="Open the figure at full size" }
  <figcaption>Figure C2. The prototype loop · <a href="figures/C2.svg" download>Download SVG</a></figcaption>
</figure>

| Step             | What happens                                                                  | Result                                              | Time           |
|------------------|-------------------------------------------------------------------------------|-----------------------------------------------------|----------------|
| 1 Clarify        | Owner and developer answer the five questions in guide A                      | One page: user task, type, owner, data sources      | One day        |
| 2 Sketch         | Several simple variants of the layout, on paper or with AI                    | Two or three sketches to choose between             | A few hours    |
| 3 Build a prototype | A working version with real, published data                                | Something users can click in                        | One to two weeks |
| 4 Test           | Three to five users try the prototype, and the specialists review the views   | A list of changes                                   | A few days     |
| 5 Launch and learn | Launch on a small scale, follow the use, improve                            | A dashboard in use, and a dashboard card (chapter 5) | Ongoing       |

Steps 3 and 4 are repeated until the owner is satisfied. Some prototypes should never be launched, and that is a good result: it is cheaper to stop after two weeks than after six months.

How a prototype becomes a lasting product is covered in chapter 4. The work step by step, with user stories and checklists, is in guide D.

**AI assistants in the work**

*Recommended.* AI assistants make it possible to get from idea to something visible much faster. Used well, they can turn steps 2 and 3 into a job of hours and days. Used badly, they can produce dashboards that look right without being right.

AI is useful for:

- making several variants of a layout from a description of the user task

- writing draft code, for example in Python or JavaScript

- writing drafts of titles, help texts and explanations

- going through a draft against the checklist in guide B and SSB's chart standard, as an extra pair of eyes

- making test plans and questions for user tests

Some rules always apply:

- No unpublished or confidential data in AI tools that are not approved for it. Prototypes are made with published figures or with synthetic data. Follow SSB's guidelines for the use of AI.

- AI makes drafts. People decide. The choice of view, default view and interpretation are subject-matter decisions.

- Every figure is checked against the source. AI can fetch the wrong table, use the wrong unit or invent values that look plausible.

- Subject-matter review is a fixed step, not something done if there is time.

- Be open about the use of AI towards the specialists and in the documentation.

*In use.* In 2026 this way of working was tried out on prototypes for some of SSB's most used statistics, including population projections, the consumer price index, population figures, names and external trade. Each prototype went through fixed steps: insight into the statistics and common misunderstandings, concept graphics, choice of tables in StatBank, building and subject-matter review. AI assistants made the drafts, and each step was approved by a person before the next started. The subject-matter divisions reviewed the result. The experience is that a prototype can be finished in days, and that it is the subject-matter review, not the building, that takes time.

## 4 Tools

Tools change quickly, and much advice about particular products is out of date after a couple of years. This chapter therefore describes how to choose. Specific tools are listed in a separate overview with a best-before date.

**Three questions decide the choice**

*Recommended.*

1.  Who will use the dashboard? The public, managers, statisticians or an operations team.

2.  Where will it be published? On ssb.no, internally, or inside a production system.

3.  Who will maintain it? Choose a tool that someone other than the developer can take over. A tool only one person knows is a risk.

**Four families of tools**

- Code on the data platform. Dashboards written in Python or R on Dapla. Gives full control, close links to data and metadata, and version control. Requires coding skills.

- BI platforms. Tools with a graphical interface where much can be made without coding. Good for fixed reports, access control and scheduled updates.

- Built into operational and production systems. Monitoring views that come with the system. Quick to adopt, but not very flexible.

- Publishing tools for ssb.no. Tools that can be embedded in the web pages and meet the requirements for universal design, mobile and design profile.

| Type of dashboard | First choice                                 | Most important to secure                     |
|-------------------|----------------------------------------------|----------------------------------------------|
| Monitoring        | Built into operational and production systems | Alerts, stability                           |
| Reporting         | BI platform                                  | Access control, fixed updates, export        |
| Exploratory       | Code on the data platform                    | Access to data, performance, version control |
| Communication     | Publishing tool for ssb.no                   | Universal design, mobile, design profile     |

<figure class="figur" id="figure-c3" markdown="span">
  [![Tool families by type of dashboard. The type gives a first choice. Who uses, publishes and maintains it decides the rest](figures/C3.svg){ loading=lazy }](figures/C3.svg){ title="Open the figure at full size" }
  <figcaption>Figure C3. Tool families by type of dashboard · <a href="figures/C3.svg" download>Download SVG</a></figcaption>
</figure>

**From prototype to production**

*Recommended.* A prototype can be made in whatever tool is quickest. A dashboard that is to last must live in a tool SSB supports, with version control, documentation and a maintainer. Clarify early whether the prototype must be rebuilt before launch, and set aside time for it.

**Data and publishing**

*In use.* Two rules from statistics production also apply to dashboards:

- Unpublished data stay internal. Exploratory and monitoring dashboards with unpublished figures must have access control.

- Published dashboards are updated at the same time as the statistics, not before. All users should get new figures at the same time.

**Examples of tools**

The overview applies as of November 2026. It is checked every six months, and the status must be confirmed by IT.

| Tool                                | Family                          | Typical use at SSB                      | Status       |
|-------------------------------------|---------------------------------|-----------------------------------------|--------------|
| Python with Dash or Plotly          | Code on the data platform       | Exploratory dashboards on Dapla         | To be clarified |
| R with Shiny                        | Code on the data platform       | Exploratory dashboards on Dapla         | To be clarified |
| Power BI                            | BI platform                     | Reporting dashboards for management     | In use       |
| Tableau                             | BI platform and publishing      | Communication dashboards on ssb.no      | To be clarified |
| Grafana                             | Built-in                        | Monitoring of systems and data flow     | In use       |
| Highcharts                          | Publishing                      | Interactive figures on ssb.no           | To be clarified |
| HTML and JavaScript on GitHub Pages | Prototype                       | Prototypes for subject-matter review    | Being tried out |

## 5 Maintenance

A dashboard most often stops working because no one is responsible for it any longer, not because the technology fails. The developer changes jobs, the source table changes, or the dashboard is left with old figures without anyone noticing.

**The dashboard card**

*Recommended.* Every dashboard gets a dashboard card: one page that states the most important things about it. The card is made before launch, and no dashboard may be launched without one (figure C4).

| Field            | Content                                                     |
|------------------|-------------------------------------------------------------|
| Purpose          | The user task, in one sentence                              |
| Type             | Monitoring, reporting, exploratory or communication         |
| Owner            | Division and named person                                   |
| Maintainer       | The person who keeps the dashboard running technically      |
| Data sources     | Tables, APIs or datasets                                    |
| Update           | How often, and whether it is automatic                      |
| Tool             | And where the code or file is kept                          |
| Next review      | Date                                                        |
| Decommissioning  | What it would take to shut it down                          |

<figure class="figur" id="figure-c4" markdown="span">
  [![The dashboard card and the life cycle. The card is made before launch and governs the rest of the dashboard's life](figures/C4.svg){ loading=lazy }](figures/C4.svg){ title="Open the figure at full size" }
  <figcaption>Figure C4. The dashboard card and the life cycle · <a href="figures/C4.svg" download>Download SVG</a></figcaption>
</figure>

**Annual review**

*Recommended.* The owner reviews the dashboard at least once a year, and more often if the data source changes. The review covers three questions: Is it used? Are the figures and explanations correct? Is there a better alternative? The answer is “continue”, “improve” or “decommission”.

**Changes**

*Recommended.* Small changes, such as a corrected text or a new period, are noted with the date on the dashboard card. Major changes in content or function are a new decision for the owner, and users are notified in the dashboard.

**Decommissioning**

*Recommended.* A dashboard should not live on just because it was once made. Low use over time, outdated content or a better alternative are reasons to shut it down. Decommissioning is done tidily: a message in the dashboard for a period, then a redirect to whatever replaces it, and archiving if the figures have been used in public debate or case handling.

No dashboard should be launched without an owner (guide A, figure A5).

## 6 Getting started: proposals

Chapters 1–5 apply to the individual dashboard project. For SSB to get a shared practice, some joint steps are also needed. Here are five proposals for the first six to twelve months. All require a decision and someone responsible (figure C5).

<figure class="figur" id="figure-c5" markdown="span">
  [![Roadmap for the first twelve months. Five shared measures that get the snowball rolling. All are proposals](figures/C5.svg){ loading=lazy }](figures/C5.svg){ title="Open the figure at full size" }
  <figcaption>Figure C5. Roadmap for the first twelve months · <a href="figures/C5.svg" download>Download SVG</a></figcaption>
</figure>

**1 A register of dashboards.** *Proposal.*

A simple overview of the dashboards that exist at SSB, built from the dashboard cards. The register shows what exists, who owns it, and what is due for review. It is the cheapest step and the one that gives the most overview.

**2 A shared starter kit.** *Proposal.*

What is needed to get started quickly: the basic layout template in guide B, palette and chart standard, templates for the dashboard card and user test, and some code examples for the most common tools. The kit is maintained by one named person or group.

**3 Three pilots.** *Proposal.*

Three dashboards made according to this guide, preferably of different types: one communication dashboard, one exploratory and one reporting dashboard. The pilots should test the way of working as much as they produce good dashboards, and the lessons are written down.

**4 A small professional network.** *Proposal.*

A meeting place for those who make dashboards, with short demos of what has been made and what has been learnt. One meeting a month is enough to keep the snowball rolling.

**5 Review after one year.** *Proposal.*

The series of guides is reviewed after one year, in the light of the pilots. What has proved to work changes status from “Recommended” to “In use”.
