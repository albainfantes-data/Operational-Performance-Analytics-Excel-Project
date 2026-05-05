*This Excel project demonstrates advanced data analysis and dashboarding capabilities using operational transaction data. The dataset was transformed using calculated fields, pivot tables, and structured analysis sheets to evaluate key performance areas, including operational efficiency, quality management, cost performance, and risk indicators.*

*An interactive executive dashboard was developed to present KPIs and insights in a clear and structured format, enabling performance monitoring across departments, warehouses, and operational segments.*

**Project Name:** Operations Performance Analytics

**Dataset Size / Rows:** 50000

**Date Completed:** 08/04/2026

**WORKBOOK AND DATASHEETS STRUCTURE**

1. **Datasheet Overview**

*The dataset contains operational transaction-level data used to evaluate efficiency, quality, cost, and risk performance.*

Key columns include:

  - **Transaction\_ID**

  - **Order\_ID**

  - **Warehouse**

  - **Department**

  - **Employee\_ID**

2. **Derived Metrics & Supporting Calculations**

*Additional helper sheets were used to support intermediate calculations and pivot table structures.*

Key columns include:

  - **Workforce\_inefficiencies**

  - **Error\_rate**

  - **High-revenue\_risky**

  - **Escalation\_drivers**

  - **Delay\_distribution**

3. **Analysis Sheets Structure**

*The dataset was organized into dedicated analysis sheets:*

  - **Operational\_Efficiency**

  → Productivity, throughput, and efficiency metrics

  - **Quality\_&\_Error\_Management**

  → Error rates, rework, and escalation analysis

  - **Cost\_&\_Revenue\_Efficiency**

  → Profitability and cost efficiency metrics

  - **Delay\_&\_Risk\_Analysis**

  → Delays, escalation drivers, and operational risks

  - **Helper\_Calculations**

  → Intermediate calculations and supporting pivot tables used to derive key metrics (e.g., time aggregations, unit conversions, and KPI components)

  - **Advanced\_Analysis**

  → Deeper analytical insights including efficiency scoring, correlation analysis, and identification of operational patterns and performance variations across segments

  - **Raw\_Operations\_Data**

  → Original dataset containing all transactional and operational records used as the foundation for analysis

*Additional “Dashboard” dataset included:*

  - **Dashboard**

  → Consolidated KPI and executive-level insights

**FORMULAS TABLE**

| Task | Formula |
| :---- | :---- |
| Operational cost per unit | \=SUM(Raw\_Operations\_Data\!P2:P50001) / SUM(Raw\_Operations\_Data\!K2:Raw\_Oper ations\_Data\!K50001) |
| Revenue impact per unit | \=SUM(Raw\_Operations\_Data\!Q2:Raw\_Op erations\_Data\!Q50001) / SUM(Raw\_Operations\_Data\!K2:Raw\_Oper ations\_Data\!K50001) |
| Margin proxy | \=C3-A3 |
| Cost per error | \=SUM(Raw\_Operations\_Data\!Q2:Raw\_Op erations\_Data\!Q50001) / Helper\_Calculations\!J3 |
| Escalation financial exposure | \=SUMIF(Raw\_Operations\_Data\!S:S; 1; Raw\_Operations\_Data\!Q:Q) |
| Revenue impact by operational failure | \=IF(OR(Raw\_Operations\_Data\!M2=1; Raw\_Operations\_Data\!N2= 1; Raw\_Operations\_Data\!R2 \> 0; Raw\_Operations\_Data\!S2 \= 1); Raw\_Operations\_Data\!Q2; "") |
| Total revenue | \=SUM(Raw\_Operations\_Data\!Q2:Q50001) |
| Total orders | \=COUNT(Raw\_Operations\_Data\!B2:Raw\_ Operations\_Data\!B50001) |
| Average delay minutes | \=AVERAGE(Raw\_Operations\_Data\!R2:Ra w\_Operations\_Data\!R50001) |
| Escalation rate | \=SUM(Raw\_Operations\_Data\!S2:Raw\_Ope rations\_Data\!S50001)\*100 / COUNT(Raw\_Operations\_Data\!B2:Raw\_O perations\_Data\!B50001) |

**Analysis & Key Findings:**

1. **Operational Efficiency** (Final results in “Operational\_Efficiency” sheet)

Units processed per employee: A pivot table was created using Employee\_ID and Units\_Processed to analyze productivity at the individual level. Results show an average of approximately 50 units processed per employee, with performance ranging from a minimum of 31 to a maximum of 75 units. While overall productivity appears relatively consistent, the variation across employees suggests differences in workload, task complexity, or individual efficiency. Further review at the employee level is recommended to identify underlying factors influencing performance and potential opportunities for optimization.

Units processed per hour: Units processed were aggregated into hourly intervals using a helper pivot table based on Processing\_Time\_Minutes and Units\_Processed. The results show 24,695 units processed in the first hour and 25,305 units in the second hour. The relatively similar output across both time intervals suggests consistent processing

performance over time. However, based solely on these results, no definitive conclusions can be drawn regarding efficiency or potential issues. Further analysis would be required to assess whether improvements in processing speed or workload distribution are necessary.

Average processing time per department: A pivot table was used to calculate the average Processing\_Time\_Minutes across departments. The overall average processing time is approximately 60.79 minutes, with minimal variation between departments, ranging from  
60.19 to 61.48 minutes. This indicates a high level of consistency in processing performance across departments. Notably, Customer Support shows the lowest average processing time, suggesting relatively higher efficiency within that function. Given the limited variations observed, whether improvements are necessary would depend on the company's performance benchmarks and operational targets.

Shift productivity differences: A pivot table was created to analyze total *Units\_Processed* by shift as a measure of productivity. Results range from 214,062 to 218,398 units processed, indicating minimal variation across shifts. The *Night* shift shows the highest total output, though the difference is not substantial. Overall, productivity appears relatively consistent between shifts, and whether improvements are necessary would depend on the company’s performance benchmarks and operational targets.

Warehouse throughput comparison: A pivot table was used to evaluate throughput by counting *Order\_ID* across warehouses. Results range from 8,199 to 8,438 orders, indicating minimal variation in throughput between warehouses. While one warehouse shows the highest volume, the differences are not significant, suggesting a relatively balanced distribution of workload. Any decision regarding performance improvement would depend on the company’s operational benchmarks and capacity expectations, and may require further analysis.

Bottlenecks (Delay Analysis): Pivot tables were used to analyze *Delay\_Minutes* across departments and warehouses to identify potential bottlenecks in processing. At the department level, results range from 264,247 to 278,263 minutes, indicating minimal variation and suggesting delays are relatively consistent across departments. In contrast, warehouse-level results range from 217,354 to 234,180 minutes, showing more noticeable variation and pointing to potential differences in processing efficiency between locations.  
Overall, the high volume of delay minutes across all segments indicates a significant impact on operational performance, and further investigation is recommended to identify underlying causes and opportunities for improvement.

Further analysis:

Underperforming regions: A pivot table was used to evaluate regional performance by aggregating key operational risk indicators, including *Error\_Flag*, *Rework\_Required*, *Delay\_Minutes*, and *Escalation\_Flag*. Results show consistently elevated values across these metrics, indicating the presence of operational inefficiencies that may negatively impact productivity and potentially affect revenue performance. While no single region stands out as significantly worse than others, the overall level of these indicators suggests that a broader review of regional operations is recommended to identify improvement opportunities.

Operational imbalance: A pivot table combining *Warehouse* and *Department* was used to assess potential operational imbalances by aggregating indicators such as delays, workload, and error-related metrics. The results show no significant variation between warehouses, suggesting that capacity utilization is relatively balanced across locations. However, the presence of similar operational issues across all segments indicates that inefficiencies may be systemic rather than isolated. As such, a broader operational review is recommended to identify and address underlying process-related challenges.

Workforce inefficiencies: Workforce performance was evaluated by aggregating key inefficiency indicators at the *Employee\_ID* level using a pivot table. The results show noticeable variation across employees, indicating differences in productivity, processing time, and operational performance. In particular, consistently high delay values were observed across all employees, suggesting that processing delays may represent a significant,  
system-wide inefficiency requiring priority attention. In contrast, other indicators such as error flags and rework occurrences remain relatively low, though still important to consider in order to identify underlying causes and potential areas for targeted improvement.

![Operational Analysis](screenshots/operational_analysis_sheet.png)
*Screenshot of correct Operational\_Analysis sheet.*

2. **Quality & Error Management** (Final results in “Quality\_&\_Error\_Management” sheet)

Error rate (% error \= error\_segment\*100 / total\_transactions) by Department, Shift, Warehouse and Category: Error rates were analyzed across departments, shifts, warehouses, and product categories, calculated as the percentage of errors relative to total transactions per segment. Results indicate that most segments maintain relatively low error rates, generally below 3%, with shifts showing slightly higher values around 5-5.1%. While these figures do not suggest major operational concerns, the presence of consistent errors

across segments is notable and warrants further review to identify potential patterns and opportunities for process improvement.

Rework rate (% rework \= rework\_employee\*100.0 / total\_transactions): The rework rate was calculated by dividing the total number of rework instances per employee by the total number of transactions processed. Results show an average rework rate of approximately 0.0091%, equivalent to 9.13% total rework instances relative to the full transaction volume.  
While percentages vary across employees, the overall rates remain consistently low indicating that rework occurrences represent a relatively small proportion of total operational activity.

Escalation correlation (% escalation \= escalations\_category\*100 / total\_escalations\_category): Escalation rates (escalations relative to total transactions per group) were analyzed across employees, shifts, departments, and warehouses using pivot tables.  
Comparative rate analysis was conducted to identify concentration patterns and assess whether elevated escalation levels align with operational factors such as processing delays, rework frequency, or workload imbalance.  
Results indicate relatively consistent escalation rates across categories, with no significant concentration suggesting systemic or individual-level issues. Nonetheless, continued monitoring is recommended.

Impact of errors on satisfaction: Error-flagged transactions were analyzed alongside their associated customer satisfaction scores to assess potential relationships between operational issues and customer experience. Results indicate that higher error counts are generally associated with lower satisfaction scores. However, a notable portion of low satisfaction ratings occur in transactions with relatively few recorded errors. This suggests that some drivers of customer dissatisfaction may not be fully captured by the existing error indicators, and additional operational review may be required.

Further analysis:

Departments causing revenue leakage: Departments were evaluated for potential revenue leakage by examining operational costs, escalation flags, error flags, and rework requirements. While the analysis revealed no large discrepancies between departments across these factors, small but consistent differences were observed, indicating areas where operational inefficiencies may subtly affect profitability. Although the variations are not extreme, they are notable enough to warrant further review to ensure that minor inefficiencies do not accumulate and impact overall revenue.

Shifts generating most escalations: Escalation-flagged transactions were analyzed by operational shift to evaluate differences in escalation rates. Results show relatively similar escalation levels across shifts, with the morning and afternoon shifts presenting slightly higher rates (7.48% and 7.44%, respectively) compared to the night shift (6.98%). These findings suggest that escalation occurrences are marginally more frequent during daytime operations, potentially reflecting higher operational complexity or customer interaction volumes during these periods. While the differences are not substantial, the slightly elevated

escalation rates in morning and afternoon shifts may warrant further review to assess whether underlying operational factors contribute to these patterns.

High-volume but low-quality segments: Operational segments were evaluated by comparing transaction volume with key quality indicators, including escalation flags, rework requirements, delay minutes, error flags, and average customer satisfaction scores across departments, employees, and warehouses. Results show that, across segments, flag indicators total approximately 2,000 instances, with an average customer satisfaction score of 3 and a mean processing delay of 268.8 minutes. While the presence of operational flags may be expected in high-activity segments, their consistent occurrence alongside moderate satisfaction levels suggests underlying inefficiencies. Addressing these issues could help reduce delays, minimize rework, and improve overall customer experience.

![Quality & Error Management](screenshots/quality_&_error_management_sheet.png)
*Screenshot of Quality\_&\_Error\_Management sheet.*

3. **Cost & Revenue Efficiency** (Final results in “Cost\_&\_Revenue\_Efficiency” sheet)

Operational cost per unit: The operational cost per unit was calculated by dividing total operational costs by the total numbers of units processed, resulting in 22.52 per unit. This indicates that, on average, each processed unit incurs approximately 22.52 in operational expenses. On its own, this metric primarily reflects the baseline operational efficiency of the process; however, its real significance becomes clearer when compared with revenue per unit, which allows evaluation of whether the operational cost structure supports profitable operations.

Revenue impact per unit: The revenue impact per unit was calculated by dividing total revenue impact by the total numbers of units processed, resulting in 85.04. This indicates that revenue per unit is more than double the operational cost, suggesting a strong positive margin at the unit level. Overall, the comparison shows that the current operational cost structure supports profitable performance, though further analysis of cost drivers and revenue distribution could provide deeper insight into efficiency and profitability.

Margin proxy (Revenue\_Impact − Operational\_Cost): A margin proxy was calculated by comparing revenue per unit (85.04) with operational cost per unit (22.52), resulting in an estimated margin of 62.52 per unit. This suggests that each processed unit generates a substantial positive return after operational costs, indicating strong unit-level profitability and operational efficiency. However, without industry benchmarks or additional cost considerations, this result should primarily be interpreted as an indicator of positive margin performance, while further evaluation may be required to determine whether the margin level is optimal relative to market standards or strategic objectives.

Cost per error (total revenue impact / total errors): The cost per error was estimated by dividing the total revenue impact associated with operational issues by the total number of recorded errors, resulting in an average cost of 6.64 per error. While the financial impact per individual error is relatively modest, the cumulative effect across all occurrences may still represent a meaningful operational cost. This suggests that reducing error frequency could contribute to improved operational efficiency and cost control over time.

Cost of delays: The financial impact of operational delays was estimated at 16,446,172.78 in total cost. This result indicates that processing delays represent a substantial financial burden for the organization. Compared with the calculated cost associated with errors, delays appear to generate a significantly greater overall impact, suggesting that inefficiencies in processing time may be one of the most important operational factors affecting financial performance. Addressing process delays could therefore provide meaningful opportunities for improving operational efficiency and protecting revenue.

Escalation financial exposure: The financial exposure associated with escalated transactions was estimated at 4,028,646.08, representing a notable impact on overall operational performance. Although this figure is lower than the financial impact attributed to processing delays, it still reflects a significant level of potential revenue loss or operational cost linked escalation events. These results suggest that while escalations may not be the primary driver of financial inefficiency, their cumulative impact remains substantial and should be monitored to identify underlying operational issues that may be contributing to escalation cases.

Further analysis:

High-cost low-value operations: Transactions were evaluated to identify operations with above-average cost (greater than 293.15) and below-average revenue impact (less than 1106.82). Results show that slightly more than 20,000 out of 50,000 transactions fall into this category. Although this represents less than half of all operations, it still constitutes a substantial portion of activity. While these transactions may still generate revenue exceeding their cost, their relatively higher cost-to-value relationship suggests potential inefficiencies.  
As such, further review may help identify opportunities to optimize processes or reduce costs associated with these operations.

High-revenue but risky segments: Operational segments (departments, employees, and warehouses) were evaluated by comparing total revenue generation with operational risk

indicators, including escalation flags, delay minutes, rework requirements, and error flags. Results show broadly similar revenue levels across segments, although certain segments exhibit slightly higher concentrations of risk indicators. Notably, these higher-risk segments also correspond to those generating the largest revenue contributions, suggesting that elevated risk behaviors may partly reflect higher transaction volumes and operational activity. However, the presence of increased operational flags within these  
revenue-generating segments may also indicate potential inefficiencies that could impact performance over time. As such, further review is recommended to determine whether these patterns are purely activity-driven or reflect underlying operational issues that could be improved.

Financial impact of operational failures: The financial impact of operational failures was estimated by identifying transactions affected by error flags, rework requirements, processing delays, or escalation events, and summing the associated revenue impact for those cases. This analysis produced a total impact of $22,330,854.66, indicating that a substantial portion of revenue is linked to transactions experiencing operational issues.  
While this figure does not necessarily represent direct losses, it highlights a significant level of revenue potentially exposed to inefficiencies or service disruptions. Given the magnitude of the affected revenue, further review is recommended to identify underlying causes and opportunities to improve operational reliability.

![Cost & Revenue Efficiency](screenshots/cost_&_revenue_efficiency_sheet.png)
*Screenshot of Cost\_&\_Revenue\_Efficiency sheet.*

4. **Delay & Risk Analysis** (Final results in “Delay\_&\_Risk\_Analysis” sheet)

Average delay by region: Average transaction delay was analyzed across regions to identify potential operational differences. Results show North America with the highest average delay (28.07 minutes) and Europe with the lowest (25.85 minutes). However, overall variation between regions is relatively small, suggesting no significant regional disparity in processing times. Despite these similar averages, individual transactions display considerable variability, with some experiencing minimal delays while others present substantially higher delay times. This inconsistency may indicate occasional operational bottlenecks or service disruptions, and therefore further review of process efficiency and peak workload management is recommended.

Delay distribution by warehouse: Average delay minutes were analyzed across warehouses to examine potential differences in operational performance. Results range from 26.21 to  
27.75 minutes, indicating relatively consistent delay levels across warehouses with no major imbalance between locations. Although the variation is limited, the presence of consistent delays across all warehouses suggests that processing bottlenecks or workload pressures may occasionally occur. Therefore, further review of operational processes and workload distribution is recommended to identify potential efficiency improvements.

Escalation drivers: Results show that across the analyzed segments (departments, employees, warehouses), a recurring pattern emerges: generally, segments with lower units processed, shorter processing times, or lower operational workload tend to have fewer escalation flags. While this relationship is not universal, it suggests that workload is a contributing factor to higher escalation occurrences. Analysis by shift indicates no consistent correlation with escalation frequency, though afternoon and morning shifts occasionally show slightly higher numbers; overall, no definitive pattern is observed. It is difficult to generalize across all segments, but the observed trends indicate that further review of workload distribution and process efficiency is recommended to help reduce escalations and improve operational performance.

Satisfaction drop due to delay: Customer satisfaction scores were analyzed against average delay minutes using a pivot table to examine whether longer processing delays correspond to lower satisfaction levels. Results show no clear decline in satisfaction as delay minutes increase. Satisfaction scores remain relatively consistent even among transactions with higher delay times, suggesting that delays alone may not be the primary factor influencing customer satisfaction in this dataset. While delays may still contribute to customer experience in certain cases, the absence of a strong observable pattern indicates that other operational or service factors may play a more significant role. Therefore, further review is recommended to identify additional drivers affecting customer satisfaction.

Shift-based delay differences: Average delay minutes were analyzed across operational shifts to identify potential differences in processing performance. Results show minimal variation between shifts, with the morning shift presenting the highest average delay (27.17 minutes) and the afternoon shift the lowest (26.68 minutes). The difference between shifts is relatively small, suggesting that delay levels are generally consistent throughout operational periods. While these results do not indicate significant shift-related inefficiencies, monitoring delay patterns across shifts may still be beneficial to ensure consistent operational performance and to identify any emerging workload or process-related issues.

Further analysis:

Operational risk clusters: Operational risk indicators, including error flags, escalation flags, rework requirements, delay minutes, and processing time, were analyzed across departments, employees, and warehouses using average values for each segment. Results show that these indicators remain relatively consistent across segments, with only minor variations observed. No segment demonstrates a significant concentration of operational issues that would clearly indicate a distinct risk cluster. While slight differences exist between segments, they do not appear substantial enough to suggest notable operational imbalances. Nevertheless, monitoring these indicators remains important to ensure that potential inefficiencies or emerging operational risks are identified and addressed over time.

Escalation hotspots: Escalation hotspots were analyzed across key operational segments, including departments, employees, warehouses, leveraging previously identified operational risk clusters. Results indicate that segments with higher levels of operational risk indicators, such as delays, rework, and error flags, tend to exhibit higher levels of escalation activity, although this relationship is not consistent across all cases.  
Additionally, areas with greater processing volumes (measured by units processed) generally show increased escalation counts, suggesting that workload intensity may contribute to higher escalation frequency. However, this pattern is not definitive, as elevated escalations may also reflect underlying operational inefficiencies or service disruptions rather than volume alone.  
Overall, while escalation activity appears to be partially influenced by both operational risk factors and workload levels, further review is recommended to determine whether these hotspots are driven primarily by volume or by correctable inefficiencies in operational processes.

Structural issues vs isolated problems: The analysis of operational risk clusters across departments, warehouses, and employees indicates that most performance metrics, such as escalation flags, delays, and rework, are relatively consistent across segments. This suggests that operational challenges are largely structural, reflecting system-wide inefficiencies rather than issues confined to specific areas.  
However, some isolated deviations were identified. Notably, the Fulfillment department exhibits higher-than-average escalation levels despite lower processing volumes, alongside elevated operational risk indicators. This pattern may point to localized inefficiencies or service disruptions within that department, distinguishing it from the broader structural trend. While these isolated cases are limited, they highlight the importance of targeted review in specific segments. Overall, the findings suggest that both system-wide process improvements and selective, segment-level interventions may be necessary to enhance operational performance.

![Delay & Risk Analysis](screenshots/delay_&_risk_analysis_sheet.png)
*Screenshot of Delay\_&\_Risk\_Analysis sheet.*

5. **Executive Dashboard Requirements** (Final results in “Dashboard” sheet and file)

KPI summary section:

 \- Total Revenue: $55,340,874,02.

  - Total Orders: 50,000.

  - Avg Delay: 26.88 min.

  - Error Rate: 14.95%.

  - Escalation Rate: 7.3%.

Operational efficiency dashboard:

  - Avg delay by region / warehouse (pivot table with dynamic range)

  - Units processed vs delay (bar chart) Quality & error dashboard:  
  - Error rate by department (pivot table with dynamic range)

  - Escalation indicators by segments (column charts) Cost & revenue performance dashboard:  
  - High-revenue risk segments (chart)

  - Cost vs revenue (pie chart) Risk & escalation overview:  
  - Delay distribution by Warehouse (pivot table with dynamic range)

  - Escalation drivers by segments (line chart)

Trend analysis (most bought product categories) (monthly/quarterly) (column chart)

Top/bottom performers (warehouse, department, shift) (pie charts) Slicers:

  - Region.

  - Warehouse.

  - Department.

  - Shift.

![Dashboard](screenshots/dashboard_sheet_file.png)
*Screenshot of Dashboard sheet and file.*

6. **Advanced analysis** (Final results in “Advanced\_Analysis” sheet)

Efficiency score (units / time): Efficiency scores were calculated across key operational segments, including departments, warehouses, and employees, to assess productivity levels in a standardized manner. The metric was derived by first aggregating total units processed and total processing time (in minutes) for each segment using pivot tables. Units per hour were then calculated and normalized into an efficiency score on a 0-100 scale, allowing for consistent comparison across segments regardless of workload volume.  
Results indicate that efficiency levels are generally high at the aggregated segment level. Department-level efficiency scores range from 99.62 to 100, while warehouse-level scores range from 98.1 to 100, suggesting consistently strong performance across these operational areas. This indicates that, at a structural level, processes are operating with high efficiency relative to processing time.  
In contrast, employee-level efficiency scores show significantly greater variation, ranging from 46.67 to 100\. While a portion of employees demonstrate efficiency levels comparable to the highest-performing segments, a considerable number fall below this range. This

variability suggests that individual performance differs more substantially than aggregated segment performance.  
These differences may be partially influenced by the nature of tasks handled by each employee, as more complex or time-intensive orders could result in lower units processed per hour. However, the observed variation may also indicate potential inefficiencies at the individual level, such as workflow inconsistencies, uneven workload distribution, or differences in operational execution.  
Overall, while efficiency remains strong across departments and warehouses, the wider distribution at the employee level highlights an opportunity for further investigation.  
Additional analysis is recommended to determine whether these variations are driven primarily by task complexity or by underlying operational factors that could be optimized to improve overall performance consistency.

Simple correlation (errors vs satisfaction): A correlation assessment was conducted to evaluate the extent to which operational errors influence customer satisfaction outcomes. Error flags were aggregated across satisfaction score levels to identify potential patterns between error frequency and perceived service quality.  
The analysis reveals a weak and inconsistent relationship between error occurrence and satisfaction scores. While the highest satisfaction levels (e.g., score of 5\) generally correspond with lower aggregated error counts, this trend does not persist across the full distribution. Notably, certain high satisfaction scores (e.g., 4.64) exhibit relatively elevated error volumes, while some of the lowest satisfaction scores (e.g., 1\) are associated with comparatively limited error counts.  
This dispersion indicates that error frequency alone is not a strong predictor of customer satisfaction within the dataset. Although errors may contribute to dissatisfaction in specific cases, the absence of a consistent pattern suggests limited explanatory power when considered in isolation.  
From an operational perspective, these findings imply that customer satisfaction is influenced by a broader set of factors beyond recorded error events. Elements such as issue resolution effectiveness, response time, service interaction quality, and overall customer experience likely play a more significant role in shaping satisfaction outcomes.  
Further analysis is therefore recommended to incorporate additional variables and develop a more comprehensive understanding of the key drivers impacting customer satisfaction.

![Advanced Analysis](screenshots/advanced_analysis_sheet.png)
*Screenshot of Advanced\_Analysis sheet.*

**Overall Conclusion**

The analysis indicates that operational performance is generally consistent across departments and warehouses, with strong efficiency at an aggregated level. However, significant delay volumes and variability at the employee level suggest underlying inefficiencies that may impact overall performance.  
While cost and revenue metrics demonstrate positive margins, a substantial portion of revenue is associated with operational risk factors such as delays and escalations.  
Overall, the findings suggest that performance challenges are primarily structural rather than isolated, highlighting the importance of process optimization and workload distribution improvements. Further investigation into employee-level variability and delay drivers is recommended to enhance operational efficiency and service quality.
