# ECO346-A2-FA24-BED-039
# ECO346 Assignment 2 – FA24-BED-039

Focus country: India (IND). Set: IND, GTM, HUN, JOR, SAU + PAK (benchmark). Language: Python.
Code: `code/` folder. Figures: `figures/` folder (SVG).

## Question 1: Ranking the world three ways

World ranks of India (out of 137): **I1 = 103, I2 = 98, I3 = 107**

![Figure 1](figures/fig1_slopegraph.svg)

**Written answer:**
(yahan apne words mein ~120 words likho)

## Question 2: How the indicators move together

Least correlated indicator: **lfp_female** (women's labor force participation)

![Figure 2a](figures/fig2a_heatmap.svg)
![Figure 2b](figures/fig2b_profiles.svg)

**Written answer:**
(yahan apne words mein ~120 words likho)

## Question 3: One country, four views

Base year: **1950**
Average annual growth of GDP per capita, 1950–2022: **2.86**

![Figure 3](figures/fig3_four_views.svg)

**Written answer:**
(yahan apne words mein ~150 words likho)

## Question 4: Your countries among the world's trajectories

Doubling year of India: **1989**
Standard deviation of log GDP per capita across the six countries: **1950 = 0.63, 2022 = 0.90**

![Figure 4a](figures/fig4a_trajectories.svg)
![Figure 4b](figures/fig4b_event_time.svg)
![Figure 4c](figures/fig4c_sigma.svg)

**Written answer:**
Question 1
Switching the formula from I1 to I2 shifts ranks only slightly—by about two positions on average—with India moving from 103 to 98 and Guatemala from 104 to 100, while Hungary and Saudi Arabia stay put. Changing the indicator from I1 to I3 causes bigger moves—around seven ranks on average—pushing Saudi Arabia from 15 to 30 and Pakistan from 116 to 128. This happens because the first five indicators correlate strongly with one another (around 0.8 to 0.9), so changing the averaging method barely alters order, whereas female labor force participation is nearly uncorrelated and brings fresh information. Still, ranks show order rather than size—India (0.670) and Guatemala (0.663) sit close together with only a tiny gap—and choices of goalposts and indicators remain arbitrary.
Question 2
Female labor force participation has almost no correlation with the other indicators (average absolute correlation near 0.04 versus 0.55 to 0.70 elsewhere), so adding it introduces a separate dimension that pulls rankings in different directions. Jordan and Saudi Arabia stand out against the broader pattern: Jordan pairs a 0.96 internet score with just 0.16 female labor force participation, while Saudi Arabia scores 0.84 to 1.00 on the other measures yet only 0.33 here. The heatmap suggests higher income and internet access usually travel together with high scores across the board, but female participation breaks that rule. Small multiples make each country's profile easy to spot at a glance, though comparing a single indicator across countries is harder.
Question 3
A logarithmic axis works better here because economic growth happens in percentages, turning steady percentage growth into a straight line, whereas a linear scale exaggerates recent gains and makes early growth look tiny. Setting 1950 as the base year shows cumulative growth across the whole sample directly, putting India around 787 in 2022—nearly 7.9 times its starting level. Using 1991 as the base would put earlier years below 100 and make post-reform growth look more dramatic, shifting visual emphasis rather than changing the underlying data. Finally, a centered five-year moving average needs two years on each side, so it stops at 2020 and leaves 2021–2022 missing, while an HP trend runs through 2022. Both treat the 2020 COVID drop and rebound differently, and HP endpoints are less reliable.
Question 4
Standard deviation across the six countries rises from 0.63 in 1950 to 0.90 in 2022 (after dipping near 0.76 around 1990), pointing to divergence over time. Across all 141 countries, standard deviation climbs even more—from 0.94 to 1.27—showing wider global divergence than in this small group. Panel 4a plots calendar years and highlights level gaps, while Panel 4b aligns countries to a shared doubling event to compare post-doubling pace and reveals a 48-year timing gap between Saudi Arabia (1963) and Guatemala (2011). Because there are only six hand-picked countries—including an oil-driven economy like Saudi Arabia—adding or dropping one can sway the spread, so these results cannot generalize to the whole world.
