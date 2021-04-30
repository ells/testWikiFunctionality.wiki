As the SARS-CoV-2 pandemic continues, focus has shifted to tracking the prevalence of particular variants over time and categorizing them as Variants of Interest (VOIs) or Variants of Concern (VOCs). The ability to track the change in frequency over time is of fundamental importance to this surveillance effort, and how those data are visualized can vary. 

The most common means of visualizing variant proportions over multiple time points is a stacked bar chart. Each bar represents a particular unit of time, that is broken down by the proportion of variants identified during that period, with the most prevalent variants (often >=5%) being labeled for clarity. Multiple time points are then represented as discrete, adjacent bars. While helpful, this view is particularly hard to compare with quantitative precision because bars do not align from one time point to the next. To aid interpretation by the reader, it is helpful to accompany a stacked bar chart with specific metrics. These can come in the form of an adjacent table, as shown below, or an interactive tool-tip that displays more information when the mouse is hovered over a region of interest in the stacked bar chart.

![variant tracker](https://github.com/ells/testWikiFunctionality/blob/main/cdc_variant_tracker_updated.png?raw=true)

>Above is an example of a refined way to display variants over time, developed by the CDC and available at the [Variant Proportions](https://covid.cdc.gov/covid-data-tracker/#variant-proportions) subsection of the [CDC COVID Data Tracker](https://covid.cdc.gov/covid-data-tracker/#datatracker-home). 

In the figure above, there are a number of subtle cues and interactive layers that provide additional context and detail to the reader. For example:
* The most recent two-week span is:
    1. highlighted with a bold selection border to focus the attention
    2. marked with a double-asterisk to denote that it is subject to change due a to sample collection and processing delay
* Only the most prevalent variants are labeled with text to prevent overplotting
* The stacked bar chart is accompanied by a color-matched table to help provide additional detail, such as estimated proportions and confidence intervals


There are alternative visualizations that depict continuous time, rather than cutting the dataset up into discrete time bins. One prominent example of this are the variants tracking visualization that is powered by Nextstrain, shown below. This methodology enables visual tracking of variant frequency over time at the cost of comparative metrics offered by discrete time bins.

![](https://github.com/ells/testWikiFunctionality/blob/main/nextstrain_smoothed_variants_over_time.png?raw=true)

>Above is an example of an integrated, smoothed view of variants over time produced by Nextstrain and integrated with the [Connecticut COVID Tracker](https://covidtrackerct.com/variant-surveillance/ )

As with maps, it is important to note that the array of Variants of Interest (VOIs) and Variants of Concern (VOCs) that are under surveillance will continue to grow and their frequencies will vary over time. Therefore, stacked bar charts can rapidly become complex and difficult to track. One way to combat information overload is to build interactive features and filters that empower users and analysts to focus on the most critical values and patterns in the visualization.