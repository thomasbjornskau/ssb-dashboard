# Part B – What makes a good dashboard?

## 1 Start with the user

It is tempting to start with what you have: a table in StatBank, a new data source or a chart type you would like to try. That easily ends in a dashboard that shows a lot and answers little. A good dashboard starts somewhere else, with who will use it and what they will use it for.

The target group must be sharper than “everyone interested in the labour market”. A journalist checking unemployment in their county before a deadline needs something different from a municipal planner following developments over ten years. It is hard to make one dashboard that serves both. Choose one main user, and let the others find what they need in StatBank or in an article.

**The user task**

Write down two to four things the user should be able to understand, investigate or keep track of. Phrase them as tasks, not as content:

- Content: “The dashboard shows employment by sex, age and county.”

- Task: “The user should be able to see whether employment in their own county has gone up or down over the last year, and whether it differs from the country as a whole.”

The second phrasing says which figures are needed, which comparisons must be included and what can be left out. Everything on the layout should be traceable to one of the tasks. Anything that cannot be belongs somewhere else.

**Context**

A figure on its own rarely means much. That 4.1 per cent of the labour force is unemployed tells you little until you know whether it is more or less than last year, than in the rest of the country, or than what is usual. The most common points of reference are:

- time: the previous period, or the same period last year

- place: the country, the county or comparable municipalities

- group: women and men, age groups, industries

- reference: an average, a target or a normal level

Choose the comparisons that fit the task and build them into the view. The user should not have to find them alone.

**The default view**

Many users never make a selection. They see what the dashboard shows when it opens, and move on. The first view must therefore be useful in itself, not an empty layout waiting for a filter.

A good default view shows the whole country and the latest period, with the most important key figures and the main view already filled in. It answers the most common user task without a single click. The filters are there for anyone who wants to go on to their own county, age group or year. If the dashboard asks the user to “select a municipality to see figures”, it has handed its job over to the user.

The rest of this guide is about visualisation, layout and interaction. All the choices there become easier once the target group, the tasks, the comparisons and the default view have been decided.

## 2 Choose the view by purpose

The same dataset can be shown in many ways, and each answers a different question. Choosing a chart therefore starts with the purpose, not the chart type. We distinguish between nine purposes:

| Purpose            | Typical question                       | Good first choices                              |
|--------------------|----------------------------------------|-------------------------------------------------|
| Change over time   | How has it changed?                    | Line, column, small multiples                   |
| Comparison         | Who has the most?                      | Horizontal bar, area-proportional circles       |
| Part-to-whole      | How large a share is each part?        | Stacked bar, treemap, pie, waffle               |
| Distribution       | How are the values spread?             | Histogram, box plot, population pyramid         |
| Relationship       | Are two quantities related?            | Scatter plot, connected scatter plot            |
| Geography          | Where is it high and low?              | Choropleth map, symbol map, flow map            |
| Ranking            | Who is at the top and bottom?          | Sorted horizontal bar                           |
| Deviation          | What stands out from the normal?       | Deviation from a reference line, colour-coded table |
| Flow               | Where do the flows go?                 | Sankey, flow diagram                            |

Figure B1 shows how one dataset on immigration gives nine different stories, depending on which purpose you choose. Change over time shows fluctuations, comparison shows which groups are largest, the map shows where they live and the flow diagram shows where they move. All are correct, but they do not say the same thing.

<figure class="figur" id="figure-b1" markdown="span">
  [![One data source, nine stories. Immigration shown according to the nine purposes](figures/B1.svg){ loading=lazy }](figures/B1.svg){ title="Open the figure at full size" }
  <figcaption>Figure B1. One data source, nine stories · <a href="figures/B1.svg" download>Download SVG</a></figcaption>
</figure>

More on each purpose, with methodological considerations and common mistakes, is in appendix B1.

**Several purposes on one layout**

A dashboard almost always combines several purposes. That is a strength, but only if the roles are clear:

- One main view carries the main question. It is the largest and sits where the eye goes first.

- The supporting views add nuance. They answer the follow-up questions: broken down by what, where, compared with whom.

- The views share axes and colours where they show the same thing. If women are orange in one chart, they are orange in all.

- Each view has its own purpose. Two views that answer the same question are one too many.

## 3 The layout

**Hierarchy and zones**

When everything on the layout has the same weight, the user does not know where to look. Data and message should stand out as more important than frames, background and decoration (figure B2).

<figure class="figur" id="figure-b2" markdown="span">
  [![Visual hierarchy. The layout should lead the eye to the most important thing first](figures/B2.svg){ loading=lazy }](figures/B2.svg){ title="Open the figure at full size" }
  <figcaption>Figure B2. Visual hierarchy · <a href="figures/B2.svg" download>Download SVG</a></figcaption>
</figure>

Some techniques that work:

- Light background, white cards. Give the layout a faintly tinted or grey background, and put each view on a white card. The card lifts the content without heavy frames. Add a thin grey hairline around it if needed.

- White space. Space between the cards and inside them does more for readability than any colour. A crowded dashboard feels chaotic however good the data are.

- Reading direction. The most important thing goes at the top left. The eye then moves right and down.

- Consistency. When similar things have the same size, position and style, the user spends their attention on interpretation, not orientation.

**Grid**

A grid gives order, balance and predictability. It also makes the dashboard easier to change later, and makes collaboration easier when designer and developer use the same grid (figure B3).

<figure class="figur" id="figure-b3" markdown="span">
  [![Grid. A shared grid gives order, balance and predictability](figures/B3.svg){ loading=lazy }](figures/B3.svg){ title="Open the figure at full size" }
  <figcaption>Figure B3. Grid · <a href="figures/B3.svg" download>Download SVG</a></figcaption>
</figure>

| Grid                                     | Suitable when                                             |
|------------------------------------------|-----------------------------------------------------------|
| 2 × 2                                    | four equally important key figures or views               |
| 3 × 3 or 4 × 3                           | many small views to be compared (small multiples)         |
| 1 + 2 or 1 + 3                           | one clear main view with supporting views                 |
| Fixed filter panel on the left or at the top | the user is to explore actively                       |

**Text layers**

Good text gives direction and makes good visualisations understandable. A dashboard has four layers of text (figure B4):

1.  Dashboard title. Concrete and informative. A question such as “How are industries developing in coastal municipalities?” can engage the reader.

2.  Chart titles. Short, left-aligned, stating what is measured, the unit and the period: “Employed persons, 15–74 years, per cent, 2015–2025”. Footnotes handle the exceptions: “The figures do not include oil and gas.”

3.  Help text. Why the dashboard exists, who it is for, how often it is updated and where the figures come from. It can sit behind an information icon, but it must be there.

4.  Source and contact. Source, time of update and whom the user can ask. A small touch that builds trust.

<figure class="figur" id="figure-b4" markdown="span">
  [![Text layers. Four levels of text make the views understandable](figures/B4.svg){ loading=lazy }](figures/B4.svg){ title="Open the figure at full size" }
  <figcaption>Figure B4. Text layers · <a href="figures/B4.svg" download>Download SVG</a></figcaption>
</figure>

Use one typeface family, fixed sizes for each level, and bold only for what really needs emphasis.

**Icons**

Icons can replace words for familiar functions such as filter, download and information, and make the layout easier for broad audiences. Keep them in one style, never let them compete with the data, and never let them be the only carrier of meaning. Illustrations belong in communication dashboards (see guide E), rarely elsewhere.

## 4 Interaction

Interactivity is what separates a dashboard from a static figure. But interaction is not a goal in itself. Every interaction should answer a question the user actually has. If the question is unclear, the interaction is superfluous.

**Four levels**

<figure class="figur" id="figure-b5" markdown="span">
  [![Four levels of interaction. Each interaction should answer a question the user actually has](figures/B5.svg){ loading=lazy }](figures/B5.svg){ title="Open the figure at full size" }
  <figcaption>Figure B5. Four levels of interaction · <a href="figures/B5.svg" download>Download SVG</a></figcaption>
</figure>

| Level          | Lets the user                  | Examples                                                                          |
|----------------|--------------------------------|-----------------------------------------------------------------------------------|
| Navigation     | find their way and get oriented | tabs, links, breadcrumbs, sharing, export                                        |
| Exploration    | narrow down and look closer at data | filter, selector, sorting, drill-down, highlighting, tooltips, zoom, search |
| Linked views   | see relationships across views | a selection in one chart controls the others, dynamic scale                       |
| Analysis       | calculate and simulate for themselves | own parameters, “what if”, export to analysis tools                        |

Most dashboards need only the first two levels, and that is exactly right. Communication dashboards almost always stay there. Exploratory dashboards often need linked views. The analysis level belongs in dashboards for specialists.

**The tools**

- Filters narrow down the dataset: year, county, industry.

- Selectors switch between a few predefined views: “men/women”, “number/per cent”.

- Sorting and ranking change the order and make the top and bottom visible.

- Drill-down goes from an aggregate level to details: from county to municipality.

- Highlighting marks something without hiding the rest.

- Tooltips give figures and explanation on hover, without taking up permanent space.

- Zoom, panning and search help in large maps and long time series.

Two rules apply to all of them: what the user has selected must always be visible. And information that exists only in a tooltip does not exist for users on mobile or using a keyboard.

**What the data structure can bear**

Not every tool suits every dataset. Simple filters and sorting work on one flat table. Drill-down requires hierarchies such as county and municipality, or industry and industry subgroup. Linked views and simulation often require close collaboration between subject-matter statistician and developer, and should be clarified early (see guide D).

## 5 The foundations in brief

**From numbers to visual form**

A visualisation translates data into visual properties. Jacques Bertin described these properties as visual variables: position, size, value (lightness), hue, texture, orientation and shape[^1]. They are suited to different things:

| Visual variable     | Distinguish categories | Show order | Show quantity     |
|---------------------|------------------------|------------|-------------------|
| Position            | YES                    | YES        | YES, most precise |
| Size                | YES                    | YES        | YES               |
| Value (lightness)   | YES                    | YES        | Roughly           |
| Texture             | YES                    | Roughly    | NO                |
| Hue                 | YES                    | NO         | NO                |
| Orientation and shape | YES                  | NO         | NO                |

The practical point is simple. Quantities are best shown with position along a common axis, as column, line and dot charts do. Hue and shape distinguish groups, but say nothing about which is largest. Value can show order, as in a map where darker means more.

<figure class="figur" id="figure-b5i" markdown="span">
  [![Seven visual variables. What each variable can express, after Jacques Bertin](figures/B5i.svg){ loading=lazy }](figures/B5i.svg){ title="Open the figure at full size" }
  <figcaption>Figure B5.i. Seven visual variables · <a href="figures/B5i.svg" download>Download SVG</a></figcaption>
</figure>

**How the eye reads a layout**

We see wholes before details. Elements that are close together are perceived as a group. Elements that resemble each other in colour, shape or size are perceived as related. The eye follows lines and edges, and fills in shapes that are only suggested[^2]. On a dashboard this means that position and similarity say something about relationships, whether we intend it or not.

Some properties are perceived almost instantly, before we consciously search: a deviating colour, a larger shape, something that moves. They are powerful means of emphasis, and that is why they must be used sparingly. When everything is emphasised, nothing is.

<figure class="figur" id="figure-b5ii" markdown="span">
  [![Gestalt principles. We see groups and relationships before we read the numbers](figures/B5ii.svg){ loading=lazy }](figures/B5ii.svg){ title="Open the figure at full size" }
  <figcaption>Figure B5.ii. Gestalt principles · <a href="figures/B5ii.svg" download>Download SVG</a></figcaption>
</figure>

**Honest visualisation**

Graphics should be based on data, and the visual order should follow the order in the data. Most mistakes are not intentional, but happen because small choices have large consequences for interpretation. A useful three-way split is:

- Ugly: messy or weak design, but the data are correct and can be read.

- Bad: correct data, but the design makes them hard to read or easy to misinterpret.

- Wrong: the presentation leads to incorrect conclusions, for example because the axis is wrong or the data are wrongly aggregated.

The most common pitfalls are shown in figure B6: too short a time span, pie charts that do not add up to a whole, dual y-axes, truncated value axes on bars, circles where the radius instead of the area follows the value, 3D and other effects, too many series in one chart, maps where large areas dominate, and figures without explanation.

<figure class="figur" id="figure-b6" markdown="span">
  [![Nine common pitfalls. Small design choices can cause big errors in interpretation](figures/B6.svg){ loading=lazy }](figures/B6.svg){ title="Open the figure at full size" }
  <figcaption>Figure B6. Nine common pitfalls · <a href="figures/B6.svg" download>Download SVG</a></figcaption>
</figure>

## 6 Accessibility and plain language

The requirements vary with the type of dashboard, but the basic principles apply to all.

**Accessibility**

The Norwegian regulations on universal design of ICT require public web solutions to follow WCAG 2.1.[^3] For dashboards this means in particular:

- Good contrast, and colour that is never the only carrier of meaning. Use text, pattern or shape as well.

- Keyboard. All filters and buttons must be reachable and usable without a mouse, and have clear labels for screen readers.

- Text alternative. Every visualisation must have a text description or an accompanying table.

- Not just hover. Tooltips and hover effects can never be the only source of information.

**Universal design**

A dashboard should be usable without prior knowledge of the interface. The interaction should be predictable, and the most important figures and interpretations should be visible without the user having to search. For published dashboards, mobile is a requirement, and is solved with responsive design, not just scaling.

**Plain language**

Titles and explanations should be precise and concrete: “Emissions by county, tonnes of CO₂ equivalents”, not “Environmental indicator”. Avoid abbreviations and internal jargon, and follow the plain-language principles of the Language Council of Norway[^4]. Consider an English or Sami version when the target group calls for it.

**Requirements by type**

|                   | Monitoring              | Reporting                        | Exploratory             | Communication                |
|-------------------|-------------------------|----------------------------------|-------------------------|------------------------------|
| WCAG              | When users need it      | Yes                              | When users need it      | Yes, in full                 |
| Mobile            | Rarely                  | Less important                   | Rarely                  | Required                     |
| Language          | Technical language fine | The organisation's terms fine    | Technical language fine | Plain language               |
| Export and table  | Little need             | PDF, Excel, printing             | Data out                | Table view and download      |

Not every requirement can be met in full from day one. Start with what matters most to the user: clear titles, understandable filters, good contrast and logical structure. Use ready-made components from SSB's design system where they exist, and improve over time.

## 7 Uncertainty and nuance

A dashboard can give too simple or too categorical a picture, often without anyone intending it. Alberto Cairo points out that one of the most common sources of misinterpretation is hidden uncertainty[^5]. A good dashboard shows both what we know and how sure we are.

**Uncertainty should be visible**

Statistics are based on samples, models and assumptions. When figures are presented without uncertainty, users lose the chance to judge how far they can trust them. Figure B7 shows four common ways of showing uncertainty:

- Bands around a curve or a projection.

- Error bars on bars or points.

- Distributions that show the range of possible values.

- Alternatives that show outcomes under different assumptions.

<figure class="figur" id="figure-b7" markdown="span">
  [![Four ways to show uncertainty. Users should see both what we know and how sure we are](figures/B7.svg){ loading=lazy }](figures/B7.svg){ title="Open the figure at full size" }
  <figcaption>Figure B7. Four ways to show uncertainty · <a href="figures/B7.svg" download>Download SVG</a></figcaption>
</figure>

The uncertainty should support the main message, not drown it. Users do not need to know the method, but they should understand that the figures have a range.

**Nuance gives insight**

Averages and totals hide variation. A good dashboard lets users break the figures down by relevant characteristics, shows variation in small multiples, and offers several ways into the same phenomenon. Users can then ask their own questions: Does this apply to me? Does it apply to everyone? The aim is to simplify without leaving out what matters.

## 8 Quality and trust

A dashboard is a public face of the statistics. Users rarely see the choices behind it, but they notice the consequences: Can the figures be trusted? Is the presentation consistent? Is it up to date?

The dashboard should support the quality principles of official statistics: relevance, accuracy, timeliness, comparability and accessibility. Source, period and definitions should be easy to find. The design should be sober, without effects that confuse or amplify the message. A dashboard should not prove anything, but give users a basis for interpreting the figures themselves.

How the dashboard is kept up to date and maintained over time is covered in guide C.

**Checklist**

Use the list in planning to agree on what matters most, and in user testing to see what is missing (see guide D). The goal is not to score high on everything, but to make deliberate choices.

| CHAPTER | A good dashboard …                                                    |
|---------|-----------------------------------------------------------------------|
| A       | … has one clear purpose and a defined target group                    |
| 1       | … turns the purpose into concrete user tasks                          |
| 1       | … gives the user relevant context and points of comparison            |
| 1       | … opens with a meaningful default view                                |
| 2       | … has chart types that fit the purpose                                |
| 2       | … has one main view and supporting views with clear roles             |
| 3       | … leads the eye to the most important thing first                     |
| 3       | … follows a consistent grid with space between elements               |
| 3       | … has titles that say what, how and when                              |
| 3       | … shows source, update and contact                                    |
| 4       | … has only interaction that answers a user question                   |
| 4       | … always shows what the user has selected                             |
| 4       | … gives clear feedback on errors                                      |
| 5       | … shows data honestly, without amplifying the message                 |
| 5       | … uses position for quantities and colour for categories              |
| 6       | … can be used with keyboard, screen reader and on mobile (when required) |
| 6       | … offers a table or download as an alternative                        |
| 7       | … shows uncertainty where it exists                                   |
| 7       | … lets users see variation, not just totals                           |

[^1]:  Jacques Bertin, Sémiologie graphique, 1967. Bertin distinguished between the two dimensions of the plane (position) and six “retinal” variables.

[^2]:  The Gestalt principles were developed by Max Wertheimer, Kurt Koffka and Wolfgang Köhler in the early twentieth century. See https://en.wikipedia.org/wiki/Gestalt_psychology.

[^3]:  See the Norwegian Authority for Universal Design of ICT: https://www.uutilsynet.no/.

[^4]:  https://sprakradet.no/klarsprak/

[^5]:  Alberto Cairo, How Charts Lie, W. W. Norton, 2019.
