## Extremely Detailed Map of The 2024 Election
https://www.nytimes.com/interactive/2025/us/elections/2024-election-map-precinct-results.html

## Purpose

The purpose of the map is to help inform users of presidential election results in America from varying degrees of distance. 
You are also able to see how results have changed in precincts from the the last election year.

## Data

From their own words, "The New York Times collected and standardized precinct-level election results from around the country, and joined this tabular data to G.I.S. precinct data to create a detailed nationwide map."

## Users

This data is recorded for the general public, but is also useful for political commentators and strategists to see how a population has changed or voted in 2024.

## Question

**Example:** How did voters vote in Blue Ash vs Reading in 2024?

<img width="2284" height="1076" alt="image" src="https://github.com/user-attachments/assets/76a033bb-fbb3-4da0-95fd-605ddb4b37ce" />

**Insights:** Blue Ash voted more Democratic, while Reading voted more Republican.

**Example:** How did voters' minds change in the urban areas vs suburbs of Ohio in 2024?

<img width="2344" height="1108" alt="image" src="https://github.com/user-attachments/assets/2a358157-414a-4154-97b6-c30858d6ad63" />
<img width="2560" height="1228" alt="image" src="https://github.com/user-attachments/assets/8775fe57-a535-47d3-a661-11fd89509358" />

**Insights:** A user could click the *Change from 2020* button and find that urban areas of Cincinnati voted more Republican in 2024, save for a small core city center that continued to grow Democratic.
Meanwhile, the surrounding suburbs shift slightly Democratic. The same can be said for Columbus. A small city center continued to grow Democratic, surrounded by increasing Republican votes in urban areas, and finally a blue ring of suburbs.
This may suggest a shift or realignment given the commonly held belief that urban areas tend to vote more Democratic, while suburban areas are more mixed.

## Visual And Interaction Choices

Red and blue for scale colors was an obvious choice, and I believe it conveys the difference in voting well.

One problem I have with the visualization is a lack of a portrayal of population.

<img width="1452" height="1094" alt="image" src="https://github.com/user-attachments/assets/453bfd37-4dfc-4e02-a060-f75ba3d169de" />
<img width="1420" height="1048" alt="image" src="https://github.com/user-attachments/assets/6626ece3-d591-48f2-9eac-4435c9e8cf18" />

In the above images, the large red precinct looks like a strong Republican victory. It is a win by an 85 pt margin, but it's only among 13 voters.
The neigboring precinct, a Democratic win of over 70 votes, is overshadowed by the larger precinct, but if their totals were combined, you'd get a clear Democratic win for the entire territory.

This example explains the other problem I have with the visualization, which is how the grouping of precincts can lead to misleading results. 
Say 1 precinct shows a win for party A with over 1000 votes. 
Say there are also 10 surrounding precincts that take up 10x as much space. Each of those precincts show a win for party B by a large margin, but only by 10 votes since they're so unpopulated.
The visualization would lead you to believe at a glance that party B had won because of its overwhelming color and space on the map. However, party A won the popular vote.

## Limitations

There are other election years linked at the bottom of the page, but you cannot view the change from 2016 to 2024 or compare these all these maps side-by-side.
