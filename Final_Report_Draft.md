# Who Can Walk to a Third Space? Free and Paid Gathering Places Across Chicago's Census Tracts

**Track 2: Research Analysis**
Clare Mathison and Sofia Finelli

> DRAFT. Remaining bracketed notes are things to fill in before submitting. Numbers come from `chicago/chicago_third_spaces.ipynb` (run December 5, 2026).

---

## RESEARCH QUESTIONS

**Q1 (Access, Clare):** How does walkable access to third spaces vary across Chicago census tracts, and how does it relate to income, race, and household car ownership?

**Q2 (Openness, Sofia):** Do the types of third spaces differ by neighborhood, specifically free public spaces (libraries, parks, community centers, places of worship) versus paid commercial ones (cafes, bars, restaurants)?

The two questions are meant to be read together. Q1 asks *how much* a neighborhood can reach on foot, and Q2 asks *what kind* of places those are, and whether you have to pay to use them. Our hypothesis going in was that lower-income tracts, and especially tracts where many households do not own a car, would have fewer third spaces within walking distance, and that the places they could reach would lean toward free public spaces rather than commercial ones.

## MOTIVATIONS

"Third spaces" are the places people spend time outside of home (the first place) and work or school (the second place): libraries, parks, cafes, bars, churches, community centers. They are where neighbors run into each other, where teenagers go after school, and where people without much space at home can spend an afternoon.

We chose Chicago because of the UT 103 cities intensive trip, where we saw how different the city feels from one neighborhood to the next, even a few miles apart. Chicago is a city with a lot of public infrastructure (the Chicago Public Library system and the Chicago Park District are both large) but it is also one of the most segregated cities in the country, so it is a good place to ask who actually gets to use that infrastructure. Clark (2020) argues that unevenness between places is "structural rather than statistical" (p. 6, quoting Neil Smith): it is produced by where investment goes, not by chance. We wanted to see whether that holds for something as everyday as where you can go to spend an afternoon.

Walkability matters most for households without a car. If you can drive, a library 2 miles away is a short trip. If you cannot, it is a 40-minute walk each way. That is why we measure access along the actual street network rather than by drawing circles on a map, and why car ownership is one of our main variables. The free versus paid question matters because a neighborhood full of cafes and bars is only "full of third spaces" for people who can afford to buy something every time they sit down.

## METHOD

All data was pulled with raw URL queries in Python and processed in one notebook (`chicago/chicago_third_spaces.ipynb`), following the workflow from Clare's Grand Rapids data analytics project and the course Labs 4, 5, 7, and 9.

**Data sources.**

| Data | Source | What we used it for |
|---|---|---|
| 2020 census tract boundaries | Chicago Data Portal ("Boundaries - Census Tracts - 2020") | Unit of analysis (789 tracts), community area names |
| ACS 2019-2023 five-year estimates | U.S. Census Bureau (tables B01003, B19013, B03002, B25044) | Population, median household income, race/ethnicity, households with no vehicle |
| Third-space locations | OpenStreetMap via `osmnx` (tags from our proposal table) | Libraries, parks, community centers, places of worship, cafes, bars/pubs, restaurants |
| Chicago Public Library branches | Chicago Data Portal ("Libraries - Locations") | Checking whether OSM is missing any official libraries |
| Walking network | OpenStreetMap via `osmnx` (`network_type="walk"`) | Measuring 15-minute walks along real streets and paths |

**How the OSM data was pulled.** `osmnx` sends queries to the Overpass API, the same engine behind Overpass Turbo (overpass-turbo.eu), so the third-space pull can be reproduced there with a query like `nwr["amenity"~"library|community_centre|place_of_worship|cafe|bar|pub|restaurant"](area.chicago); nwr["leisure"="park"](area.chicago);`. We chose tags using OSM's taginfo site, which shows how each tag is used worldwide. For example, `amenity=library` appears on about 114,000 objects, 88% of which also have a name, but only 26% have opening hours (taginfo, accessed December 5, 2026). That is why we could count libraries but not check whether they are open when people need them.

**Cleaning.** We kept named points for every category except parks, converted building outlines to centroids (as in Lab 9), and removed duplicates. Parks were kept as polygons, since you can walk into a park from many points along its edge. We dropped park fragments smaller than 500 square meters (mostly medians). This left 851 parks, 2,366 restaurants, 1,815 places of worship, 915 bars and pubs, 811 cafes, 105 libraries, and 95 community centers. We dropped three tracts with fewer than 100 residents (O'Hare and similar), leaving 786 tracts, and 776 of those have an ACS median income.

**Data quality check.** Because OSM is volunteer-mapped, we checked it against the official Chicago Public Library list. All 82 CPL branches matched an OSM library within 150 meters, so the library layer is complete. We could not do the same check for restaurants, bars, and cafes (see limitations).

**Measuring walkable access.** We downloaded the full Chicago walking network (363,169 intersections and 609,335 street and path segments). A 15-minute walk is about 1,200 meters at a normal pace (4.8 km/h). A first version measured from the center of each tract, but in lakefront tracts like Lincoln Park and Lake View the center fell inside the park itself, which made busy neighborhoods look empty. So instead we sampled five street points inside each tract (not inside a park), measured everything reachable within 1,200 meters of walking from each one, and averaged the five. In total that is 3,930 starting points. For each tract we calculated:

- **Third spaces reachable**: number of places within a 15-minute walk (total, free, commercial)
- **Variety**: how many of the seven categories can be reached (0 to 7)
- **Free share**: the percent of reachable places that are free
- **Walk to the nearest library and nearest park** in meters

**Statistics.** Following the approach Clare used in her Grand Rapids project, we sorted tracts into four median-income quartiles (194 tracts each), compared medians, and used Spearman correlations and Kruskal-Wallis tests. We added three things for the final: (1) a regression of access on income, race, car ownership, and population density together, so we can see each factor while holding the others constant, (2) a chi-square test of free versus commercial places by income quartile for Q2, and (3) global and local Moran's I to see whether access clusters spatially. To find the people most affected, we flagged tracts that are in the top 25% for car-free households **and** the bottom 25% for third spaces reachable.

**Visualization.** We made two non-spatial plots and four maps using quantile breaks (five classes with roughly the same number of tracts), each with a title, legend, scale bar, north arrow, and basemap. We also made an interactive web map (`chicago/interactive_map.html`) with folium, where you can click any tract to see its numbers and toggle layers.

## RESULTS

### Q1: Access by income, race, and car ownership

The median Chicago tract can reach 34 third spaces within a 15-minute walk: about 18 free ones and 9 commercial ones. The median walk to the nearest park is about 330 meters (4 minutes), but the median walk to the nearest library is about 1,140 meters (14 minutes).

**Table 1. Median values by income quartile**

| | Q1 (lowest) | Q2 | Q3 | Q4 (highest) |
|---|---|---|---|---|
| Third spaces reachable | 29.9 | 22.0 | 37.0 | 93.5 |
| Free public reachable | 23.7 | 14.8 | 16.2 | 19.4 |
| Commercial reachable | 3.2 | 5.7 | 16.9 | 74.8 |
| % of reachable spaces that are free | 87.0 | 67.5 | 44.5 | 21.8 |
| Walk to nearest library (m) | 1,162 | 1,200 | 1,080 | 1,088 |
| % households with no car | 35.5 | 23.6 | 15.3 | 18.0 |

Total access rises with income (Spearman rho = 0.36), and the highest-income quartile can reach about three times as many third spaces as the others. But almost all of that gap is commercial. Commercial access climbs steeply with income (rho = 0.58, from about 3 places in Q1 to about 75 in Q4), while free public access does not (rho = -0.16). The lowest-income quartile actually has the *most* free public spaces within walking distance. The Kruskal-Wallis tests confirm the quartiles differ for every access measure (p < 0.001), except walking distance to the nearest library (p = 0.28). Libraries are spread fairly evenly across income groups, which matches what the CPL branch map would suggest.

One surprise is that the second quartile, not the first, has the lowest total access (22 places). These are mostly lower-middle-income tracts on the Southwest and Northwest Sides, which are more spread out and have fewer of both kinds of places.

**Race.** Tracts with a higher share of white residents reach more third spaces (rho = 0.52) and many more commercial ones (rho = 0.73). Majority-Black tracts reach a median of 28 places, majority-Hispanic tracts 18, and majority-white tracts 97. Majority-Black tracts have plenty of free spaces nearby (median 22) but almost no commercial ones (median 2). Majority-Hispanic tracts have the lowest free access of any group (median 11), the strongest negative relationship in the free column (rho = -0.40).

**Car ownership.** Citywide, tracts with more car-free households actually have *more* walkable third spaces (rho = 0.41), mostly because car-free households cluster in dense neighborhoods near the lake and downtown. The regression helps separate these factors. Holding density, income, and race constant, each additional 10 percentage points of car-free households is linked to about 32% more third spaces reachable, each additional $10,000 in median income to about 8.5% more, and each additional 10 points of Black or Hispanic residents to about 5% and 8% fewer, respectively (all p < 0.001; R-squared = 0.68). So race is still associated with lower access even after accounting for income and density.

The citywide pattern hides the people it fails. Eight tracts are in the top 25% for car-free households *and* the bottom 25% for access. They are home to about 19,400 people and 3,400 households with no car. Six of the eight are majority Black, and all are on the South Side (Riverdale, Pullman, West Englewood, New City, Auburn Gresham, South Chicago, and Douglas). From these tracts a resident can reach roughly 7 to 16 third spaces on foot, and almost none of them are cafes, bars, or restaurants.

**Clustering.** Access is very strongly clustered (Moran's I = 0.89, p = 0.001). There are 122 high-access hot-spot tracts and 249 low-access cold-spot tracts.

### Q2: Free public versus commercial third spaces

**Table 2. Third spaces located in each income quartile's tracts**

| | Commercial | Free public | % free |
|---|---|---|---|
| Q1 (lowest) | 274 | 968 | 77.9 |
| Q2 | 439 | 668 | 60.3 |
| Q3 | 852 | 578 | 40.4 |
| Q4 (highest) | 2,413 | 611 | 20.2 |

The mix of third spaces changes sharply with income. In the lowest-income tracts, 78% of the third spaces are free, while in the highest-income tracts only 20% are (chi-square = 1,406.5, df = 3, p < 0.001). The same pattern shows up in what people can walk to: the share of reachable places that are free falls from 87% in Q1 to 22% in Q4 (Kruskal-Wallis H = 325.8, p < 0.001; Spearman rho with income = -0.66).

Places of worship make up a large part of this. They are 58% of all third spaces in Q1 tracts but only 9% in Q4 tracts, while restaurants go from 15% to 45%, bars from 3% to 19%, and cafes from 5% to 16%. Because a church is free but not open to everyone in the same way a library or park is, we re-ran the free share without places of worship. The pattern stays almost as strong (median free share 63% in Q1 vs. 13% in Q4; rho = -0.63), so it is not only about churches.

By race, 87% of third spaces in majority-Black tracts are free, compared with 51% in majority-Hispanic tracts and 21% in majority-white tracts. The free share is also extremely clustered (Moran's I = 0.93, p = 0.001).

## VISUALIZATION FINDINGS

**Figure 1** (`chicago/map_access.png`)

![Figure 1](chicago/map_access.png)

This map shades each tract by the number of third spaces reachable within a 15-minute walk, using five quantile classes. The darkest tracts (79 or more places) form a solid band along the lake from Rogers Park through the Loop and down to Hyde Park, plus the West Town and Logan Square area. The lightest tracts (fewer than 16) cover the far Northwest Side near O'Hare, the Southwest Side, and the far South Side. There is a visible break south of about 47th Street, apart from Hyde Park and South Shore near the lake. Some of these light areas are suburban-style neighborhoods where most people drive, which is why the next map matters.

**Figure 2** (`chicago/map_nocar_gap.png`)

![Figure 2](chicago/map_nocar_gap.png)

This map shades tracts by the percent of households with no car, with the eight "car-free and access-poor" tracts outlined in red. Car-free households are concentrated along the lake on the North Side, where access is also high (darkest blue in Figure 2 lines up with the darkest red in Figure 1). On the West and South Sides there are also many tracts where 39 to 75% of households have no car, and that is where all eight outlined tracts are. This is the clearest picture of the Q1 answer: the people least able to drive somewhere else are the ones with the fewest places to walk to.

**Figure 3** (`chicago/map_free_share.png`)

![Figure 3](chicago/map_free_share.png)

This map shows what share of each tract's reachable third spaces are free, from dark pink (mostly paid) to dark green (mostly free). The North Side lakefront and the downtown neighborhoods are almost entirely pink: only 8 to 24% of what people can walk to is free. The South Side and the West Side (Austin, Garfield Park, North Lawndale) are dark green, where 88 to 100% of reachable places are free. This map almost traces Chicago's racial geography, which is the main Q2 finding. In lower-income Black neighborhoods, social life within walking distance depends almost entirely on free public and religious institutions.

**Figure 4** (`chicago/map_lisa_clusters.png`)

![Figure 4](chicago/map_lisa_clusters.png)

The cluster map colors each tract by whether it is a significant hot spot (high access surrounded by high access), cold spot, or neither. The 122 hot-spot tracts form one connected area from the Loop north through Lincoln Park, Lake View, and Uptown, with an arm reaching west into West Town and Logan Square. The 249 cold spots form three large areas: the far Northwest Side near O'Hare, the Southwest Side, and nearly the whole far South Side. Unlike Clare's Grand Rapids project, where the hot and cold spots were small pockets, here more than 45% of tracts fall into a significant cluster, which shows how segmented Chicago's access is. Comparing with Figure 2, the Northwest and Southwest cold spots have few car-free households, while the far South Side cold spot has many, which is why all eight flagged tracts are there.

**Figure 5** (`chicago/boxplot_free_commercial_by_income.png`)

![Figure 5](chicago/boxplot_free_commercial_by_income.png)

These two boxplots put the free and commercial counts side by side. On the left, free public spaces are fairly flat across income groups, and the lowest-income group has the highest median and the widest spread. On the right, commercial places barely register in Q1 and Q2 and then rise sharply in Q3 and Q4, with some tracts reaching more than 400. The difference in shape between the two panels is the whole story of the income gap.

**Figure 6** (`chicago/scatter_nocar_vs_access.png`)

![Figure 6](chicago/scatter_nocar_vs_access.png)

Each dot is a tract, colored by its majority race or ethnicity. The overall trend goes up (more car-free households, more access), driven by the purple majority-white tracts in the upper right. The dashed lines mark the top 25% for car-free households and the bottom 25% for access. The lower-right corner, the car-free and access-poor tracts, is almost all green (majority Black).

**Figure 7: Interactive map** (`chicago/interactive_map.html`, open the file in a browser)

The web map lets you switch between the access, car-free, and free-share layers, outline the car-free and access-poor tracts, turn on the actual point locations, and hover over any tract to see its numbers. The two screenshots compare tracts where a similar share of households have no car (about 40 to 48%). In Riverdale (tract 5401.02, far South Side, median income about $24,600), a resident can walk to about 12 third spaces, and 11 of them are free. In a Lake View tract (0619.02, North Side, median income about $92,000), a resident can walk to about 91, but only 11 of those are free and 79 are cafes, bars, and restaurants. Both tracts have the same number of free places nearby. The difference between them is almost entirely in places you pay to use. That is the Q1 and Q2 findings together in two clicks: car-free residents on the North Side have far more options, but most of those options cost money.

<!-- SCREENSHOTS -->

## DISCUSSION


1. **Consumers versus citizens.** Clark (2020) argues that the smart cities industry is "designed to create consumers rather than serve citizens" (p. 6), and that markets are built to serve places "with the ability and the willingness to pay" (p. 6). She is writing about urban technology, but our Q2 results show the same logic in ordinary third spaces. Commercial third spaces follow purchasing power: the number of cafes, bars, and restaurants within walking distance rises from about 3 in the lowest-income quartile to about 75 in the highest. Free public places (libraries, parks, community centers, churches) do not follow income, and they make up 87% of what residents of the lowest-income tracts can walk to. In other words, on the North Side a person mostly experiences third spaces as a consumer, while on the South and West Sides they mostly experience them as a citizen or congregation member. This extends Clark's point: the public and nonprofit institutions that serve citizens are carrying almost all of the social infrastructure in the neighborhoods the market skips, so cuts to library hours or park programming would hit those neighborhoods hardest.

2. **Uneven development, not random variation.** Clark (2020) writes that "uneven investment is the core problem" (p. 18), and that inequalities are a feature rather than a bug of how development happens. Our maps fit that framing. Access is extremely clustered (Moran's I = 0.89 for access and 0.93 for the free share), so low access is not scattered randomly across the city. It forms large connected areas on the South, Southwest, and far Northwest Sides. The regression also showed that tracts with more Black and Hispanic residents reach fewer third spaces even after holding income and density constant, which points to a history of disinvestment rather than just lower incomes today. Our analysis does not test causes, but the pattern matches the kind of structured unevenness Clark describes.

3. **Data representation: what OSM counts, and the "mud" it leaves out.** Mattern (2021) argues that city dashboards decide which variables matter, and "whatever is not readily operationalizable or measurable is simply bracketed out" (p. 41). She also points out that these displays rarely tell users "where the data come from, about whose interests they serve" (p. 42). Our project depends on OpenStreetMap, which is mapped by volunteers, so its coverage depends on who chooses to map where. (Mattern even shows a New York City mayoral dashboard built on OpenStreetMap data, p. 27.) Following her point, we tried to show where our data come from instead of treating them as a neutral picture. The library check came out complete (82 of 82 CPL branches), but we could not verify restaurants, bars, and cafes, so some of the commercial gap on the South Side may be a mapping gap rather than a real absence. That would be a data-justice issue in itself: the neighborhoods that are least visible in volunteer and commercial data are the ones that look emptiest on our map.

4. **Choosing what counts as a third space.** Our categories come from OSM tags, which leave out informal gathering places like barbershops, corner stores, laundromats, front stoops, and block parties. These are often central to social life in the neighborhoods our analysis rates as "low access." Clark (2020) warns that in data-driven projects "cities ... are flat, undifferentiated terrains" (p. 26), and that collecting large amounts of data "flattens the specific and smooths over the outliers" (p. 26). Our project ran into this directly. The citywide correlation says car-free households have *better* access (rho = 0.41), and if we had stopped there we would have missed the eight South Side tracts where that is not true. Looking at the outliers, not just the average, is what found the people most affected. At the same time, Mattern (2021) relays Ruha Benjamin's warning that "hot-spotting" places on a map can end up "fixing people into 'stigmatizing categories'" (p. 39). Calling South Side tracts "access-poor" risks exactly that, when our own Q2 results show they are rich in churches, parks, and community centers. Their gap is in places to *buy* time, not places to gather. As Mattern puts it, "we can't know our cities merely through a screen" (p. 48), so the next step for this kind of work would be talking to residents about where they actually spend time.

**Implications for planning.** First, free public third spaces are not evenly valuable: they matter most where commercial options are missing, so library and park investments should be prioritized in tracts like the eight we flagged, and especially extended hours and programming. Second, a "15-minute city" goal measured only by counting amenities would rate the North Side highly, but much of that access costs money. Planners should look at the free share as well as the count. Third, the Southwest Side tracts with low access but more car ownership may need different solutions (transit or bike connections) than the South Side car-free tracts.

**Limitations.** (1) OSM may undercount businesses in some neighborhoods, and we could only verify libraries. (2) OSM rarely records opening hours (only about a quarter of libraries worldwide have them on taginfo), so we cannot tell whether a place is open in the evening or on weekends. We also treat every place equally: a large regional park and a tiny playground lot both count as one park, and we do not account for opening hours, cost, safety, or whether a space feels welcoming. (3) We measure distance on the street network but not barriers like highways that are unpleasant to cross, or the experience of walking at night. (4) Results describe tracts, not individuals, and show associations, not causes. (5) Five sampled points per tract is an approximation of where people live.

## GROUP CONTRIBUTION

**[Edit to match what you each actually did.]**

- **Clare:** Q1 (walkable access). Set up the data pipeline (Census ACS, tract boundaries, OSM walking network), built the 15-minute walk access measure, ran the income, race, and car-ownership statistics and regression, and made Figures 1, 2, 4, 5, and 6. Adapted the workflow and map style from her individual Grand Rapids data analytics project.
- **Sofia:** Q2 (openness). Defined the free vs. commercial categories, pulled and cleaned the OSM third-space points, ran the CPL library check, the chi-square and free-share analysis, and made Figure 3.
- **Both:** Research design and proposal, interactive map, interpretation, discussion, and presentation.

## DATA AND CODE

GitHub: https://github.com/sfinelli-cpu/Final-Project---UT-435-FA-26

Everything is in the `chicago/` folder: `chicago_third_spaces.ipynb` (full analysis), the raw pulls (`acs_cook_tracts.csv`, `chicago_tracts_2020.csv`, `osm_third_spaces.geojson`), the results (`summary_by_income_quartile.csv`, `test_results.csv`), the analysis dataset (`tracts_with_access.geojson`), the figures, and `interactive_map.html`.

## REFERENCES

Clark, J. (2020). Chapter 1: Uneven innovation: The evolution of the urban technology project. In *Uneven innovation: The work of smart cities* (pp. 1-30). Columbia University Press.

Mattern, S. (2021). Chapter 1: City console. In *A city is not a computer: Other urban intelligences* (pp. 18-50). Princeton University Press.

Boeing, G. (2017). OSMnx: New methods for acquiring, constructing, analyzing, and visualizing complex street networks. *Computers, Environment and Urban Systems, 65*, 126-139.

City of Chicago. Chicago Data Portal: Boundaries - Census Tracts - 2020; Libraries - Locations. Accessed December 5, 2026.

OpenStreetMap contributors. OpenStreetMap data, accessed via Overpass API, December 5, 2026.

OpenStreetMap taginfo. amenity=library. https://taginfo.openstreetmap.org/tags/amenity=library. Accessed December 5, 2026.

Overpass Turbo. https://overpass-turbo.eu/.

U.S. Census Bureau. American Community Survey 2019-2023 5-Year Estimates, Tables B01003, B03002, B19013, B25044.
