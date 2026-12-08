# Appendix B1: The nine purposes, one by one

## How to use this appendix

Guide B says that choosing a chart starts with the purpose. This appendix goes through the nine purposes one by one, following the same template: what the purpose is, typical questions, chart types with examples from Statistics Norway's statistics, main rules, common mistakes and what is particular to a dashboard.

The structure follows the Financial Times' Visual Vocabulary, which uses the same nine categories and shows more than 70 chart types[^6]. The appendix includes only the types most relevant to official statistics.

| Purpose in the guide  | FT category      |
|-----------------------|------------------|
| 1 Change over time    | Change over time |
| 2 Comparison          | Magnitude        |
| 3 Part-to-whole       | Part-to-whole    |
| 4 Distribution        | Distribution     |
| 5 Relationship        | Correlation      |
| 6 Geography           | Spatial          |
| 7 Ranking             | Ranking          |
| 8 Deviation           | Deviation        |
| 9 Flow                | Flow             |

The examples refer to statistics that Statistics Norway publishes. They have been chosen to show breadth, and are not an overview of which dashboards exist.

## 1 Change over time

*How has it changed?*

This is the most common purpose in official statistics. Time runs along the x-axis, and the view should bring out trend, turning points, seasonal patterns and breaks. The reader almost always wants to know two things: where we are now, and whether it is unusual.

<figure class="figur" id="figure-v1" markdown="span">
  [![Change over time. How has it changed? Eight rules and seven chart types](figures/V1.svg){ loading=lazy }](figures/V1.svg){ title="Open the figure at full size" }
  <figcaption>Figure V1. Change over time · <a href="figures/V1.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- How has the consumer price index developed over the last twelve months?

- When did house prices turn, and how fast?

- Has the total fertility rate fallen steadily, or in jumps?

**Chart types**

| Chart type                        | Use it when                                          | Example from Statistics Norway                      |
|-----------------------------------|------------------------------------------------------|-----------------------------------------------------|
| Line chart                        | the quantity is continuous and there are many periods | Unemployment in the LFS, seasonally adjusted, by month |
| Column chart                      | each period has its own total, and there are few periods | Births per year, net immigration per year       |
| Small multiples                   | many series are to be compared                       | House price index by region, one panel per region   |
| Slope chart                       | only two points in time matter, for many units       | Share of older people in municipalities, now and ten years ago |
| Stacked area chart                | the composition changes over time                    | Electricity production from hydro, wind and thermal |
| Calendar heatmap                  | the pattern repeats through the year                 | Overnight stays per month over several years        |
| Line with band or alternatives    | the figures are projections                          | The population projections (see figure B7)         |

**How to do it**

- Give equal spacing to periods of equal length. Show gaps where figures are missing.

- Choose the time span to fit the question. The whole history gives context, the last year gives detail. Often both are needed.

- Use lines for what is measured continuously, and columns for period totals.

- Make the zero line clear when values are both positive and negative.

- Annotate turning points and known events: the pandemic, rule changes, breaks in the time series.

- With many series, use small multiples, or grey lines with one highlighted.

- If growth is to be compared, index the series to 100 in a common base year and say so in the title.

- Show preliminary figures and projections differently from final figures, for example dashed or lighter.

**Common mistakes**

- Dual y-axes that create a relationship that does not exist.
- Lines drawn straight across a break in the series or across missing periods.
- So many lines that none can be followed.
- A time span chosen because it gives the steepest curve.

**On a dashboard**

Give the period selector a sensible default, for example the last ten years. Let users switch between seasonally adjusted and unadjusted where both exist. Decide whether the y-axis should follow when the user changes area, and say so clearly. A fixed axis makes areas comparable, while a free axis shows the shape of each series.

## 2 Comparison

*Who has the most?*

The purpose is to show levels in different categories, so that the reader sees what is large and small, and how large the differences are. Bars are almost always the best choice, because the eye compares lengths from a common baseline more precisely than area, angle and colour.

<figure class="figur" id="figure-v2" markdown="span">
  [![Comparison. Who has the most? Seven rules and seven chart types](figures/V2.svg){ loading=lazy }](figures/V2.svg){ title="Open the figure at full size" }
  <figcaption>Figure V2. Comparison · <a href="figures/V2.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- Which industries have the most employed persons?

- How much do municipalities' expenditure per inhabitant on health and care services vary?

- How much do different occupations earn, and how large is the difference between women and men?

**Chart types**

| Chart type             | Use it when                                                                 | Example from Statistics Norway                      |
|------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------|
| Horizontal bar chart   | the names are long or the categories many                                   | Employed persons by industry                        |
| Vertical column chart  | the categories are few and have a natural order                             | Monthly earnings by level of education              |
| Grouped bar chart      | two or three groups are compared within each category                       | Monthly earnings for women and men by occupation    |
| Dot plot               | the categories are very many, or zero is not a meaningful starting point    | KOSTRA key figures for the municipalities in a municipality group |
| Dumbbell chart         | the distance between two values is the point                                | Earnings for women and men in each industry         |
| Proportional symbols   | a few values of very different size should give an impression of volume     | Export value of oil, gas, fish and metals           |
| Pictogram              | the audience is broad and the units can be counted                          | Livestock in agriculture, cars by fuel type         |

**How to do it**

- Start with bars. Change only when you have a reason.

- Lay the bars horizontally when the labels are long.

- Sort by size, unless the categories have a natural order such as age or level of education.

- Always start bars at zero. If zero is meaningless, use dots.

- Highlight the total and what the reader should look at with one colour. Leave the rest grey.

- Write the values directly next to the bars instead of using a legend.

- Use area only when needed, and let the area follow the value, not the radius.

**Common mistakes**

- A value axis that does not start at zero.

- Stacked bars when the point is to compare levels.

- One colour per bar without the colour meaning anything.

- Radar charts, which make the shape more important than the figures.

**On a dashboard**

Comparison becomes personal when users can find their own unit. Offer search by municipality, highlight the selected one against the rest, and add a reference line for the country or the municipality group. Let users sort, but choose the default sorting yourself.

## 3 Part-to-whole

*How large a share is each part?*

Here the point is how a total is made up. The purpose assumes a true whole: the parts are mutually exclusive and add up to the total. Readers rarely need exact shares, but want to know what is largest, and whether something makes up a half, a third or almost nothing.

<figure class="figur" id="figure-v3" markdown="span">
  [![Part-to-whole. How large a share is each? Six rules and seven chart types](figures/V3.svg){ loading=lazy }](figures/V3.svg){ title="Open the figure at full size" }
  <figcaption>Figure V3. Part-to-whole · <a href="figures/V3.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- How much of power production comes from wind?

- What do households spend their money on?

- How did the population change last year: how much was natural increase, and how much was immigration?

**Chart types**

| Chart type            | Use it when                                                  | Example from Statistics Norway                                |
|-----------------------|--------------------------------------------------------------|---------------------------------------------------------------|
| 100% stacked bar      | the composition is compared between groups or years          | Household types by county                                     |
| Pie chart             | there are two to five parts, and a rough impression is enough | Residents in and outside urban settlements                   |
| Treemap               | the parts are many and arranged in levels                    | The weights in the consumer price index, from main group to subgroup |
| Waffle chart          | “x out of 100” is to be explained to a broad audience        | Immigrants as a share of the population                       |
| Waterfall chart       | a total is built up of positive and negative contributions   | Population change: births, deaths, immigration and emigration |
| Stacked area chart    | the composition is followed over time                        | Energy use by energy product                                  |
| Marimekko             | two breakdowns are shown at the same time                    | Employed persons by industry and sector                       |

**How to do it**

- Use pie charts with care: few parts, and never several side by side for comparison.

- Sort the parts by size and gather the smallest in “Other”. Say how much “Other” amounts to.

- Show both number and share where both matter.

- Explain the hierarchy when the parts have sub-parts.

- Say clearly what 100 per cent is. If you do not show the whole total, say how much of it is included.

- Keep colours and order stable between views and over time.

**Common mistakes**

- Parts that do not add up to a whole. This often happens in surveys where several answers are possible, for example on media use.

- Many small slices that no one can tell apart.

- Ordinary stacked bars when the reader is to compare the segments in the middle. Only the bottom segment has a common baseline.

- 3D pies and “exploded” pies.

**On a dashboard**

Let users switch between number and per cent. Hierarchies are well suited to drill-down, for example from main group to subgroup in the consumer price index. “Other” can open on click, so that the default view is tidy while the details are still available.

## 4 Distribution

*How are the values spread?*

An average says little about how most people are doing. Distribution views show where the values cluster, how wide the spread is, whether the distribution is skewed, and whether some values lie far outside. For statistics on income, earnings, wealth and age, this is often the most important purpose.

<figure class="figur" id="figure-v4" markdown="span">
  [![Distribution. How are the values spread? Six rules and seven chart types](figures/V4.svg){ loading=lazy }](figures/V4.svg){ title="Open the figure at full size" }
  <figcaption>Figure V4. Distribution · <a href="figures/V4.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- How is after-tax income distributed among households?

- How wide is the spread of earnings within an occupation?

- How is the municipality's population distributed by age and sex?

**Chart types**

| Chart type                   | Use it when                                    | Example from Statistics Norway                      |
|------------------------------|------------------------------------------------|-----------------------------------------------------|
| Histogram                    | one numerical variable is shown for everyone   | Monthly earnings for all employees                  |
| Box plot                     | the distribution is compared between groups    | Earnings by occupation, with median and quartiles   |
| Population pyramid           | age and sex are shown together                 | The population on 1 January                         |
| Bars per decile              | the audience does not know box plots           | After-tax income in each tenth of households        |
| Cumulative curve             | concentration is the point                     | Share of wealth owned by the richest                |
| Strip plot                   | there are few enough units for all to be shown | All municipalities on one KOSTRA indicator          |
| Violin or density plot       | the shape matters and the users are specialists | House prices per square metre in different areas   |

**How to do it**

- Choose the bin width deliberately, and state it. Try an alternative to see whether the picture changes.

- Use the median rather than the mean when the distribution is skewed. Mark both if useful.

- Add reference lines for the median, and for thresholds such as the low-income line.

- In population pyramids: use equal age intervals, per cent to show structure and numbers to show scale.

- Mark open-ended intervals clearly, for example “NOK 1.5 million and over”.

- Explain the terms in the view: median, quartile, decile.

**Common mistakes**

- Different bin widths without this being marked.

- A tail that has been cut off without saying so.

- Many overlapping curves in the same panel.

- Only the mean, when the spread is what is interesting.

**On a dashboard**

Distributions come alive when users can place themselves: “Where do your earnings lie?” At the same time, be mindful of confidentiality. When users filter down to small groups, intervals can become so thin that figures cannot be shown. The dashboard must then say that figures are missing, and not show an empty or misleading distribution.

## 5 Relationship

*Are two quantities related?*

The purpose is to show the relationship between two or more variables: whether they increase together, move in opposite directions or have nothing to do with each other. The view shows a pattern, not a cause, and that must be said.

<figure class="figur" id="figure-v5" markdown="span">
  [![Relationship. Are two quantities related? Seven rules and five chart types](figures/V5.svg){ loading=lazy }](figures/V5.svg){ title="Open the figure at full size" }
  <figcaption>Figure V5. Relationship · <a href="figures/V5.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- Do municipalities with a high level of education also have high median income?

- Does employment among immigrants increase with length of residence?

- How have unemployment and job vacancies moved in relation to each other?

**Chart types**

| Chart type                       | Use it when                                    | Example from Statistics Norway                       |
|----------------------------------|------------------------------------------------|------------------------------------------------------|
| Scatter plot                     | two numerical variables are shown for many units | Municipalities by level of education and median income |
| Bubble chart                     | a third quantity is to be included             | The same, with population as bubble size             |
| Connected scatter plot           | two quantities are followed over time          | Unemployment and job vacancies per quarter           |
| Heatmap                          | two breakdowns are crossed                     | Sickness absence by industry and quarter             |
| Small multiples of scatter plots | the relationship may differ between groups     | The same plot by region or municipality group        |

**How to do it**

- Put the explanatory variable on the x-axis and what is to be explained on the y-axis. Write the units on the axes.

- Label the points that stand out. Without labels a scatter plot is anonymous.

- Let the bubbles' area follow the value, and show a size legend.

- If there are very many points, use transparency or divide the area into bins.

- If you add a trend line, say which method it is based on.

- Use arrows and start and end labels when points are connected over time.

- Say clearly that correlation is not causation.

**Common mistakes**

- Dual y-axes in a line chart to “show” that two series follow each other.

- Conclusions about individuals from figures for municipalities. That municipalities with high education have high income does not mean that this applies to each inhabitant.

- Too many colours and groups in the same plot.

- Points connected by a line when the order means nothing.

**On a dashboard**

The tooltip is crucial here, because it tells users which point they are looking at. Let users search for and highlight their own municipality. In exploratory dashboards a selection in the scatter plot can control the other views (see figure B6).

## 6 Geography

*Where is it high and low?*

Maps are right when the place is part of the message: when the pattern follows coast and inland, town and country, north and south. If the location does not change the message, a sorted bar is better. Maps are good at showing patterns and poor at reading off exact values.

<figure class="figur" id="figure-v6" markdown="span">
  [![Geography. Where is it high and low? Eight rules and six chart types](figures/V6.svg){ loading=lazy }](figures/V6.svg){ title="Open the figure at full size" }
  <figcaption>Figure V6. Geography · <a href="figures/V6.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- Where is the population growing, and where is it falling?
- Where are there most holiday homes per inhabitant?
- Where do people live densely, regardless of municipal boundaries?

**Chart types**

| Chart type      | Use it when                                                 | Example from Statistics Norway                    |
|-----------------|-------------------------------------------------------------|---------------------------------------------------|
| Choropleth map  | shares or rates are shown per area                          | Share of older people in the municipalities       |
| Symbol map      | numbers are shown per place                                 | Holiday homes per municipality, population in urban settlements |
| Grid map        | the pattern is to be shown independently of administrative boundaries | Population on the statistical grid      |
| Tile map        | all units are to have equal weight                          | The counties as squares of equal size             |
| Dot map         | density and spread are the point                            | Settlement pattern                                |
| Flow map        | movement between places is to be shown                     | Commuting between municipalities                  |

**How to do it**

- Use maps only when geography is essential.

- Show shares and rates in choropleth maps, never numbers. Large areas attract attention regardless.

- State how the classes are divided, and stick to four to six classes.

- Use symbols for numbers, and let the area follow the value.

- Use one colour from light to dark for low to high, and two colours with a neutral midpoint for deviations around a reference.

- State which municipal and county structure the map is based on. The structure has changed several times.

- Use inset maps for small, dense areas such as the Oslo region.

- Show change as small multiples with the same legend, not as animation.

**Common mistakes**

- Numbers in choropleth maps, so that populous municipalities are always darkest.
- Rainbow colours.
- Class breaks that change between panels without saying so.
- Small municipalities that disappear between the large ones.

**On a dashboard**

Always place a sorted bar chart or a table next to the map. It allows exact reading and is necessary for users who cannot use the map. Let a search for a municipality zoom the map, and let a click in the map control the other views.

## 7 Ranking

*Who is at the top and bottom?*

Ranking resembles comparison, but here the order is the message itself. The position matters more than the value: who is first, who is last, and where am I? The purpose is popular and easy to misuse, because a ranking always looks certain.

<figure class="figur" id="figure-v7" markdown="span">
  [![Ranking. Who is at the top and bottom? Six rules and five chart types](figures/V7.svg){ loading=lazy }](figures/V7.svg){ title="Open the figure at full size" }
  <figcaption>Figure V7. Ranking · <a href="figures/V7.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- Which municipalities have the highest median income?

- Which first names are most common, and how has the top list changed?

- Where does Norway rank in Europe on price level?

**Chart types**

| Chart type                    | Use it when                                                 | Example from Statistics Norway                             |
|-------------------------------|-------------------------------------------------------------|------------------------------------------------------------|
| Sorted horizontal bar         | a top list is shown with values                             | The most common first names                                |
| Dot strip                     | very many units are shown on one line, with some highlighted | All municipalities by median income, with your own municipality marked |
| Slope chart                   | the position changes between two points in time             | Industries by value added, now and twenty years ago        |
| Bump chart                    | the position is followed over several periods               | The most common first names over a hundred years           |
| Table with embedded bars      | the values must be readable exactly                         | Price levels in European countries, EU = 100               |

**How to do it**

- Sort explicitly, with the largest at the top.

- Show the value next to the position. A ranking hides whether the gap is large or small.

- Highlight what the user cares about, such as their own municipality or Norway, and leave the rest grey.

- Show the top and bottom, and the user's own position, rather than a list of 357 rows.

- Rank rates and shares, not numbers. Otherwise the largest always come out on top.

- Be careful when the differences are small. In sample surveys and small municipalities the order may be due to chance.

**Common mistakes**

- Ranking units whose margins of error overlap.

- Bump charts with so many lines that they become a tangle.

- Alphabetical order when the point is size.

- Position without value, so that tenth place looks much worse than ninth.

**On a dashboard**

“Find my municipality” is the most important function. Show the position, the value and the nearest neighbours in the order. Let users narrow down to comparable units, for example the same municipality group in KOSTRA. That makes the ranking fairer.

## 8 Deviation

*What stands out from the normal?*

Deviation shows the difference from a reference: zero, a target, an average, the previous period or an expected level. The view shows both direction and size. The purpose is central in monitoring dashboards, and in all statistics where the question is “more or less than”.

<figure class="figur" id="figure-v8" markdown="span">
  [![Deviation. What stands out from the normal? Six rules and six chart types](figures/V8.svg){ loading=lazy }](figures/V8.svg){ title="Open the figure at full size" }
  <figcaption>Figure V8. Deviation · <a href="figures/V8.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- Which product groups have risen more in price than the consumer price index as a whole?

- Does Norway have a surplus or a deficit in trade in goods, and how has it changed?

- Which industries have higher sickness absence than average?

**Chart types**

| Chart type                         | Use it when                                    | Example from Statistics Norway                         |
|------------------------------------|------------------------------------------------|--------------------------------------------------------|
| Deviation bars                     | values lie above and below a reference         | Price change per product group against total CPI       |
| Line with shaded surplus and deficit | the sign changes over time                   | The trade balance in external trade in goods           |
| Diverging stacked bar              | answers fall on two sides                      | Manufacturing managers' assessments in the business tendency survey |
| Line with reference band           | something is measured against a normal level   | Deaths per week compared with previous years           |
| Index with reference equal to 100  | level is measured against a common standard    | Price levels in European countries                     |
| Colour-coded table                 | many units and indicators are shown at once    | KOSTRA key figures against the average for the municipality group |

**How to do it**

- Say what the reference is, preferably in the title: “Deviation from the national average”.

- Make the reference line clear.

- Use two colours with a neutral midpoint, and the same scale on both sides.

- Sort by deviation when the categories have no natural order.

- Show the level as well where needed. A deviation alone does not say whether the starting point is high or low.

- Be precise about per cent and percentage points.

**Common mistakes**

- A reference that is not explained.

- Red and green. The pair is hard for people with colour vision deficiency, and it puts a judgement into the figures. A decrease is not always bad.

- Different scales on each side of the reference.

- Mixing up per cent and percentage points.

**On a dashboard**

Let users choose the reference: the country, the county, the municipality group or the previous year. A threshold filter such as “show only deviations above five per cent” helps in exploratory and monitoring dashboards. The default view must have a reference that makes sense without the user choosing.

## 9 Flow

*Where do the flows go?*

Flow shows movement between states, groups or places: how much goes from what to what. Such data have their own structure, with nodes and links, and need their own chart types. Flow diagrams can give great insight, but quickly become unreadable.

<figure class="figur" id="figure-v9" markdown="span">
  [![Flow. Where do the flows go? Seven rules and six chart types](figures/V9.svg){ loading=lazy }](figures/V9.svg){ title="Open the figure at full size" }
  <figcaption>Figure V9. Flow · <a href="figures/V9.svg" download>Download SVG</a></figcaption>
</figure>

**Typical questions**

- Where do people move from and to?

- How do pupils progress through upper secondary education: how many complete, switch or drop out?

- How does energy flow from source to use?

**Chart types**

| Chart type             | Use it when                                               | Example from Statistics Norway                      |
|------------------------|-----------------------------------------------------------|-----------------------------------------------------|
| Sankey diagram         | an account is shown, where what goes in comes out         | The energy balance, from supply to final use        |
| Alluvial diagram       | groups are followed through stages or time                | Completion of upper secondary education             |
| Chord diagram          | a few units exchange with each other                      | Migration between regions                           |
| Matrix as heatmap      | the units are many                                        | Commuting between municipalities, input-output between industries |
| Flow map               | the flows have a geography                                | External trade by country                           |
| Waterfall chart        | a stock changes through contributions                     | The population from one year to the next            |

**How to do it**

- Choose the form by the structure of the data: stages, mutual exchange or geography.

- Define nodes, links, unit and period before you draw.

- Let the thickness follow the quantity, without a minimum width that inflates small flows.

- Arrange the nodes so that as few flows as possible cross.

- Colour by source, and preferably grey with one flow highlighted.

- Gather small flows in “Other”, and say how much they amount to.

- Say whether the figures are gross or net, and show the direction.

**Common mistakes**

- So many nodes that the diagram becomes a tangle.

- Net figures that hide large flows in both directions.

- Stocks and flows mixed in the same diagram.

- Rainbow colours and 3D ribbons.

**On a dashboard**

Flow diagrams gain a lot from interaction. When users point at a node, all flows in and out are highlighted. Offer a filter on source and switching between gross and net. A flow diagram cannot be read by a screen reader, so a table as an alternative is essential.

[^6]:  Financial Times, Visual Vocabulary: https://ft-interactive.github.io/visual-vocabulary/. Source code and poster: https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary.
