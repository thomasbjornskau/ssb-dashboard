# Part E – How do we build the prototype?

## About this guide

Guide D describes the five steps in a dashboard project: clarify, sketch, build a prototype, test, and launch and learn. This guide is about step 3, the build itself. It is written for those who have the user story and the chosen sketch and are to turn them into something users can click in.

The build goes through five stages (figure E1):

1.  Dataset: find, fetch, clean and join the data

2.  Chart: choose the view and link the data to it

3.  Interaction: add selections, filters and highlighting

4.  Presentation: assemble the layout with arrangement, text and typography

5.  Publishing: make the prototype ready for users

<figure class="figur" id="figure-e1" markdown="span">
  [![The build process. From user story to user in five steps, with a check in each](figures/E1.svg){ loading=lazy }](figures/E1.svg){ title="Open the figure at full size" }
  <figcaption>Figure E1. The build process · <a href="figures/E1.svg" download>Download SVG</a></figcaption>
</figure>

The process was designed for BI tools such as Tableau and Power BI, but the stages are the same when the dashboard is written in code and when an AI assistant makes the drafts. Appendix E2 shows the tasks in each stage for the three ways of working.

Three rules apply throughout:

- Build in order, but go back. A chart that does not work often means that the dataset must be structured differently. That is normal.

- Every stage ends with a check. It is cheaper to find an error in the dataset than in the finished dashboard.

- AI makes drafts. People decide. The rules in guide C, chapter 3, apply: only published or synthetic data in AI tools, and every figure is checked against the source.

*Two examples*

The guide follows two dashboards on earnings through all the stages. They build on the same statistics, but are made for very different users. The difference between them shows the difference between an exploratory dashboard and a communication dashboard better than a definition can.

|            | Internal: pay differences                                                                                                                            | External: pay in your occupation                                                         |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Type       | Exploratory                                                                                                                                          | Communication                                                                            |
| User       | Statisticians in wage statistics                                                                                                                     | The public, for example someone considering an occupation                                |
| The question | Where is the pay difference between women and men largest, what is it related to, and does it lie in agreed pay or in the additional payments?    | What do people in my occupation earn, and is there a difference between women and men?   |
| Data       | Table 11421 (sex, age, working hours, sector, industry) joined with 11419 (occupation and industry). Pay components, quartiles and number of full-time equivalents | Table 11418, monthly earnings by occupation, sex, sector and working hours |
| Selections | Seven: year, sector, working hours, measure, industry, occupational group and pay component                                                         | One: occupation                                                                          |
| Views      | One main view and three supporting views                                                                                                             | Three key figures, two charts and an explanation of the figures                          |
| Tool       | Python with Plotly Dash on Dapla, AI-assisted                                                                                                        | Prototype built with the work process for dissemination prototypes, published on GitHub Pages |
| Published  | Internally                                                                                                                                           | As a prototype, before any launch on ssb.no                                              |

The internal example builds on the example in guide D, with more variables and one more table. It can bear the complexity because the users know the figures. The external one builds on the earnings prototype being developed in the series of dissemination prototypes for Statistics Norway's most used statistics.

Both examples were made for the guide, but use real tables. The figures in the illustrations have been removed or invented.

## 1 Dataset

The aim of this stage is a clean dataset that contains what the user story needs, and no more.

**Tasks**

- Identify the data. Which tables or datasets answer the question? Choose the smallest that will do.

- Fetch them. Write the query against the StatBank API, or read the files from the data platform. Store the raw data unchanged, so that you can go back to them.

- Transform them. Convert to long format: one row per observation, one column per variable. Most chart tools and libraries expect this format.

- Join if needed. Add other datasets, for example code lists with names or groupings. Check that the join does not lose or duplicate rows.

**Check**

This is the stage where most errors arise, and where they are easiest to fix (guide D, figure D3):

- Read the metadata. Which codes, units and years exist, and what do they mean?

- Separate totals from detail. Many tables have totals and subgroups in the same list.

- Read the status symbols. In StatBank “:” means the figure is suppressed for confidentiality, “..” that it is missing, “.” that it cannot occur and “-” that it is zero. Missing figures must never become zero.

- Look for breaks. New codes, changed definitions or a new method can make years non-comparable.

- Count, do not estimate. The number of codes, groups and years should be counted from the data.

**AI can help**

AI assistants are good at writing queries and transformations. Give the assistant the table's metadata and the user story, and ask for code that is easy to read, with a list of assumptions. Check the result against the raw data: the number of rows, a couple of random values and that no status symbols have turned into numbers.

*Internal.* The statistician fetches two tables. Table 11421 gives earnings by sex, age, working hours, sector and industry. It has 125 industry codes where main sections and subgroups are mixed, so she uses the code list for industry section, which gives 23 values. “All industries” and “Unknown” are separated out before ranking, and one industry lacks figures for full-time employees in 2025. Table 11419 gives earnings by occupation and industry, and is joined on industry, sector, sex, working hours and year. From both, the pay components are fetched: agreed monthly earnings, irregular additional payments, bonuses and overtime. She also fetches the quartiles and the number of full-time equivalents, so that the dashboard can show the spread and how many people a figure is based on.

Three things are checked specifically. The first is the definition: which components are included in monthly earnings? According to “About the statistics”, monthly earnings consist of agreed monthly earnings, irregular additional payments and bonuses. Overtime is not included. The components can therefore be stacked to make monthly earnings, while overtime must be shown separately. Monthly earnings are also converted to full-time equivalents, so that full-time and part-time can be compared. The second is the join: occupation by industry gives many small groups, and several figures are suppressed. The third is that quartiles cannot be added up or averaged. The dataset is stored as Parquet files in long format, one per table, and the join is done in code.

*External.* Table 11418 has 582 occupation codes at four levels, from “Managers” to individual occupations such as “Human resource managers”, in the same list. The prototype uses the code list for occupations at the four-digit level, because that is where people recognise their own occupation. It fetches median monthly earnings for women, men and both sexes, for all years from 2015, for full-time employees and all sectors. Many occupations have few employees, and the figures for one of the sexes are often suppressed. That decides which occupations can show the difference between women and men, and it must be explained in the prototype. The raw data are stored unchanged in the prototype's data folder, with a source file describing each query.

**Deliverable**

A dataset in long format, the raw data unchanged, and a short description of what has been done and checked.

## 2 Chart

The aim of this stage is one view per question, linked to the data and checked.

**Tasks**

- Choose chart or map. The purpose in the user story points to a few chart types (appendix B1). Start with the main view.

- Link the data to the chart. Decide which variable goes on which axis, what determines colour, and what should be a filter.

- Adjust the properties. Axes and scale, sorting, colours, gridlines and lines, following SSB's chart standard. Bar charts start at zero. Categories are sorted by value when their order means nothing in itself.

- Put it into words. Title, axis titles, units and concepts. Use SSB's names for concepts and series, not your own abbreviations.

**Check**

- Compare three to five figures in the chart with the source.

- Check units and rounding: NOK or NOK thousand, per cent or percentage points.

- Check that missing values are shown as missing.

- Check that the colours can be distinguished by people with colour vision deficiency.

**AI can help**

AI can make the chart code and suggest variants. It can also go through the chart against the chart standard. The choice of chart type is a subject-matter choice, and you make it yourself.

*Internal.* The main view is a horizontal bar chart of women's earnings as a percentage of men's per industry section, sorted from largest to smallest difference. A dashed line shows the level for all industries, instead of “All industries” appearing as one of the bars. Three supporting views add nuance: a time series, a bar chart of women and men by age, and a stacked bar chart that splits monthly earnings into agreed pay, irregular additional payments and bonuses for women and men. The last shows whether the difference lies in basic pay or in the additional payments. The quartiles are shown as a range around the median, not as separate bars. The statistician wrote the code with Plotly in Python, with an AI assistant making the first draft.

*External.* The prototype has two charts. The first shows the development of median monthly earnings for the selected occupation, with one line for women and one for men, and a thin grey line for all occupations as a reference. The second places the occupation among all occupations: each occupation is a dot by women's earnings as a percentage of men's, and the selected occupation is highlighted. Three key figures above the charts show the median earnings in the occupation, women's earnings as a percentage of men's, and how the occupation compares with all occupations. That is all. A communication dashboard gains by showing less.

**Deliverable**

The main view and any supporting views, linked to the data and checked.

## 3 Interaction

The aim of this stage is selections that help users find their own answer, without making the dashboard harder to understand.

**Tasks**

- Set up filters and selections. Which selections does the user story need? Each selection should answer a question the user actually has.

- Add interactivity. Mouseover with values, highlighting of the selected category, and drill-down from main section to subgroup.

- Build the logic. Decide what happens when the user selects, and what is shown when a combination has no data.

**Rules**

- Few selections. Each new selection doubles the number of combinations that must work and be checked.

- All views follow the selection. A filter that works on only one view creates misinterpretation.

- The default view is the first thing users see, and most never change it (guide B, chapter 1).

- Interaction can be skipped. If one good chart answers the question, no selections are needed. The arrows in figure E1 that go from chart directly to presentation show this.

**Check**

Choose three combinations, preferably one that is common, one that is rare and one that lacks data, and check that the figures match the source.

**AI can help**

AI is good at writing the logic between selections and views, for example callbacks in Dash. Ask the assistant to explain the logic in plain words before you accept the code.

*Internal.* Seven selections: year, sector, working hours, measure (median, mean or quartiles), industry, occupational group and pay component. The default view is the latest year, all sectors, full-time employees, median and total monthly earnings. The statistician can click on an industry section in the main view and drill down to the industry groups, and click on a bar to see the occupations in the industry. When a group is based on few full-time equivalents, this is shown in the mouseover text. That is a lot of selections, but the users know the figures and know what they are looking for. Seven selections mean many combinations, and the check must cover the difficult ones: an occupation in a small industry, part-time and quartiles. In the user test no one found the switch from median to mean (guide D, figure D4), so the selection was moved close to the key figures.

*External.* One selection: occupation, with search, because no one wants to scroll through several hundred occupations. The selection controls both charts and all the key figures. The default view is an occupation many people know, not the first in the alphabet. Occupations where the figures for women or men are suppressed can be selected, but show an explanation instead of an empty line.

**Deliverable**

Selections and interactivity that work for all combinations, with a list of which combinations have been checked.

## 4 Presentation

The aim of this stage is a layout that users understand without explanation.

**Tasks**

- Layout. Assemble the layout following the basic template in guide B: title and lead text, selections, key figures, main view, supporting views, and source and contact at the bottom.

- Typography and colours. Use SSB's design profile and chart standard. Emphasise what matters most, and tone down the rest.

- Dashboard or story. A dashboard shows everything at once. A story leads users through the material in sequence. A story often suits the public better.

- The text layer. Lead text, help texts, mouseover text, explanations and caveats (guide B). Write the texts now, not at the end.

- Icons and illustrations, when they help users understand, not as decoration.

**Check**

- Universal design: contrast, keyboard navigation, and the figures as a table or download.

- Plain language: can someone outside the specialist community read the texts?

- For published dashboards: does the layout work on mobile?

**AI can help**

AI can write drafts of the title, lead text and help texts, and go through the texts for plain language. The specialists approve all texts that interpret the figures.

*Internal.* One page following the basic template. The lead text says what the pay difference is measured as, and that it is not adjusted for occupation or education. That is enough text for this user group. The statisticians want the figures, not explanations of things they already know.

*External.* A story in five parts: a question at the top (“What do people in your occupation earn?”), the selector and the key figures, the development for women and men, the occupation among all occupations, and at the bottom a concept graphic explaining how the earnings figures are made and what they do not show: the figures refer to November, they are before tax, and they include agreed pay, irregular additional payments and bonuses, but not overtime, payments in kind or holiday pay. The most important explanation concerns the difference between women and men: that it is not adjusted for age, education or seniority, and that it therefore says nothing about equal pay for equal work. The text is written for someone who has never used StatBank. The median is explained in one sentence where it is first used.

**Deliverable**

A clickable prototype with text, ready for user testing in step 4 of guide D.

## 5 Publishing

The aim of this stage is that the prototype can be used where the users are, with the right figures at the right time. The launch itself is described in guide D, step 5. This section covers what must be built.

**Tasks**

- Choose where it is published. Internally on the data platform, inside a production system, or on ssb.no.

- Embed it. On ssb.no the dashboard is embedded in a page or article in the publishing system. The surrounding context, with lead text, article and links to the statistics, is part of the product.

- Set up the update. The figures should be fetched automatically from the source, not entered by hand.

- Set up release timing. Published dashboards are updated at the same time as the statistics, not before. Unpublished figures require access control.

**Check**

- Does the dashboard show the same figures as StatBank after the latest update?

- Is it clear how old the figures are, and when they will next be updated?

- Has a dashboard card been filled in (guide C, chapter 5)?

*Internal.* The dashboard runs on Dapla and is deployed from a repository with version control. It shows only published figures and therefore needs no extra access control. Guide F describes how this is done on Dapla.

*External.* The prototype is published on GitHub Pages, clearly marked as a prototype, so that the specialists can review it via a link. If it is to become part of ssb.no, it must be embedded in the publishing system, follow the design profile and be updated at the same time as the statistics. That requires the communication department and a new decision by the owner.

**Deliverable**

A prototype published where users will use it, with automatic updating and a dashboard card.

## 6 Subject-matter division and communication

Responsibility shifts during the build. The subject-matter division has the main responsibility for dataset, chart and interaction, because that is where the subject-matter choices are made. Communication has the main responsibility for presentation and publishing when the public is the audience. The handover happens around interaction and presentation, and that is where collaboration matters most.

How much room communication gets depends on the type of dashboard (figure E2):

- Monitoring and exploratory dashboards are made by and for the specialists. Communication is hardly involved.

- Reporting dashboards for managers need help with presentation, but are published internally.

- Communication dashboards need both from the start. Communication should be involved from the clarification stage, not only when the layout is to be polished.

<figure class="figur" id="figure-e2" markdown="span">
  [![Subject-matter division and communications. Responsibility shifts during the build, and how far depends on the type of dashboard](figures/E2.svg){ loading=lazy }](figures/E2.svg){ title="Open the figure at full size" }
  <figcaption>Figure E2. Subject-matter division and communications · <a href="figures/E2.svg" download>Download SVG</a></figcaption>
</figure>

**When the public is the audience**

A communication dashboard is built through the same stages, but five things are different:

1.  One question. The public arrive with one question and leave when it is answered. Build around it.

2.  Few selections. One selection that drives the whole page, such as occupation, municipality or name, is often enough.

3.  More explanation, less data. What users need is what the figures mean and what they do not show. A concept graphic explaining how the figures are made often does more good than one more chart.

4.  Mobile first. Most people see the dashboard on their phone.

5.  Stricter requirements at launch: universal design, design profile, and updating at the same time as the statistics.

<figure class="figur" id="figure-e3" markdown="span">
  [![Two dashboards, built layer by layer. The same statistics and the same steps, but very different results](figures/E3.svg){ loading=lazy }](figures/E3.svg){ title="Open the figure at full size" }
  <figcaption>Figure E3. Two dashboards, built layer by layer · <a href="figures/E3.svg" download>Download SVG</a></figcaption>
</figure>

## Appendix E1 Screenshots from the prototypes

<figure class="figur" id="figure-e4" markdown="span">
  [![The communication dashboard: earnings in your occupation. One selection, three key figures and two charts on one screen](figures/E4.svg){ loading=lazy }](figures/E4.svg){ title="Open the figure at full size" }
  <figcaption>Figure E4. The communication dashboard: earnings in your occupation · <a href="figures/E4.svg" download>Download SVG</a></figcaption>
</figure>

<figure class="figur" id="figure-e5" markdown="span">
  [![The exploratory dashboard: earnings gaps. Shared selections, key figures that follow the selections, and one tab per purpose](figures/E5.svg){ loading=lazy }](figures/E5.svg){ title="Open the figure at full size" }
  <figcaption>Figure E5. The exploratory dashboard: earnings gaps · <a href="figures/E5.svg" download>Download SVG</a></figcaption>
</figure>

## Appendix E2 Tasks per stage in three ways of working

The overview shows how the tasks are solved in BI tools, in code and with an AI assistant. The tool names are examples. The status of the tools at SSB is given in guide C, chapter 4.

| Stage        | BI tool (Tableau, Power BI)                        | Code (Python, R)                                                                   | AI assistant                                                 |
|--------------|----------------------------------------------------|------------------------------------------------------------------------------------|--------------------------------------------------------------|
| Dataset      | Data source and joins in the tool, calculated fields | Query against the API, reading Parquet, transformation with pandas, polars or dplyr | Draft query and transformation, list of assumptions       |
| Chart        | Drag fields to rows, columns and marks             | Plotly, matplotlib or ggplot2                                                      | Draft chart code, review against the chart standard          |
| Interaction  | Filters, parameters and actions                    | Callbacks in Dash, reactive in Shiny                                               | Draft logic, explained in plain words                        |
| Presentation | Dashboard or story in the tool                     | Layout in Dash or Shiny, or HTML and CSS                                           | Draft text layer, plain language                             |
| Publishing   | Publishing to a server or embedding                | Running on the data platform, or a static page                                     | Draft documentation and dashboard card                       |
