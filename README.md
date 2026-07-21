# nyc-rider-reatil_consumer-insights

# Analyzing NYC Commuter Behavior: Predictive Models for Luxury Retail Expansion and Commuter behaviors

This data science portfolio project explores the correlation between subway ridership, predestrian mobility and retail revenue output across New York City from 2020 through 2025. By merging 3 data-sets to correlate high volume stations and walking areas with consumer perchaing amounts.

# Business Problem &  Focus
*Core Question: Do local transit and pedestrian foot traffic patterns reveal intent luxury shopping behavior, or do they simply reflect standard commuting cycles?

For luxury retail brands to understand the true intent behind foot traffic density is crucial for maximizing store labor efficiency, timing of experiential marketing campaigns, and choosing prime real estate based on foot traffic. 

# Data Strategy & Built
To solve this problem, I used three independent open-source datasets were I cleaned, and integrated:
1. NYC Hourly Pedestrian Counts: Disaggregated, multiple years of traffic logs tracking core Manhattan, Brooklyn, and Bronx retail corridors.
2. MTA Subway Station Infrastructure: Mapping data in transit network analyzing how MTA subway transit act as direct lines for local shopping areas. Instead of assuming street traffic is random to commercial destination zones.
3. NYS Taxable Sales & Purchases: Macroeconomic regional sales tax revenues tracking billions of dollars in consumer purchasing volume.

# Achievements:
* Standardized irregular data layouts and text dates (e.g., raw `Oct24_AM` structures into uniform features).
* Overrode complex text-to-number data types to clean out currency strings containing commas and trailing text characters.
* Resolved Pandas alignment by ensuring both datasets spoke the exact same integer time formats for a clean join merge.

#Key Insights & Visual Proof
* The Revenue Link: Utilizing Seaborn visualization layers, our model mathematically proves that aggregated annual street density serves as a reliable leading indicator for retail performance.
* By isolating hourly traffic windows (`AM`, `PM`, `MD`), the data reveals that premier shopping destination corridors such as 5th Avenue and East Fordham Road sustain continuous, high volume activity throughout the Weekends (MD) hours.

# Strategic Recommendations
1. Abandon Commuter Scheduling: Luxury brands should allocate physical boutique labor and visual storefront promotional updates from standard corporate 9-to-5 commuter rush hour peaks.
2. Optimize the Core Window: Compress operational budgets and prioritize experiential activations specifically between 11:30 AM and 3:30 PM, capturing the peak weekend consumer traffic proven by these plots.
