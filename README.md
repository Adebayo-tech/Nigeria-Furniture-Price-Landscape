# Nigeria Furniture Price Landscape
 
A study of publicly listed furniture prices in Nigeria, with a focus on Kaduna, and an illustrative stock-mix model built with Excel Solver.
 
**Question:** How do furniture asking prices differ across sources and categories, and how could a business allocate capital across product categories?
 
## Dashboard
 
![Furniture price dashboard](dashboard.png)
 
## Data
 
- **155 listings** collected on 28 December 2026 (148 marked for inclusion after review; the dashboard counts all 155).
- **53 listings** are from Kaduna.
- Compiled with AI assistance from public pages.
 
| Source | Listings |
|---|---|
| Jiji.ng | 74 |
| Vento Furniture | 52 |
| HOG Furniture | 13 |
| Facebook Marketplace | 11 |
| Oba Interior Concept | 3 |
| 616 Gallery Furniture | 2 |
 
## Key observations
 
- **Source matters.** Median bed/bedroom set prices (included, new or condition not stated) range from ₦200,000 on Facebook Marketplace (3 listings) to about ₦8.19M at Vento (10 listings). Contents and quality differ.
- **Kaduna bed sets** have a median asking price of ₦875,000, against ₦2.1M across all sources (10 and 38 listings).
- **Premium prices shape two categories.** Vento supplies 20 of 25 sofa/chair set listings and 22 of 24 dining set listings.
 
## Optimisation model
 
![Excel Solver optimisation model](optimization-model.png)
 
An **illustrative scenario** that allocates ₦300M across seven categories to maximise potential revenue within assumed share limits.
 
| Result | Value |
|---|---|
| Units | 81 |
| Capital allocated | ₦299.75M |
| Potential revenue | ₦461.15M |
| Potential gross margin | ₦161.40M |
 
### Assumptions
 
- Prices are median asking prices from all collected sources, not only Kaduna.
- Cost is assumed to be 65% of selling price. It is a placeholder, not a measured cost.
- Every unit is assumed to sell. There are no demand limits.
- Share limits are assumptions informed by listing counts, not sales.
- Solver used the GRG Nonlinear engine with integer constraints and a 1% tolerance.
 
## Limitations
 
- These are asking prices, not completed sales.
- The sample is small and not random.
- Some listings may be repeated, outdated or placeholder prices.
- The results are not a buying or investment recommendation.
 
## Next steps
 
Add actual costs, sales and demand data, compare like-for-like products and test other cost ratios.
 
## Files
 
- `Furniture-Price-Optimization.xlsx`: data, summaries, dashboard and Solver model
 
## Tools
 
Microsoft Excel (PivotTables, charts, Solver)
 
## Author
 
**Abdulganiyu Sodeeq Adebayo (Bayo)**, Bayo Analytics
 
