### MDx-ANALYTICS

This analyses is aimed at the validation of the MRCG Tecan DNA extraction platform as a contingency backup for our primarily-used QIAsymphony DNA extraction platform. 

###  Scientific Context
If our only primary automated extraction platform (QIAsymphony) in MRC unit The Gambia at LSHTM experiences unexpected downtime or hardware failure, automated extraction pauses.
The objective is to establish a data driven validation to see if the Tecan extraction platform can serve as an immediate and reliable backup without compromising downstream processes.

### Study Design
 * Paired study layout using n = 7 identical NPS samples extracted simultaneously on both platforms.
 * Extracted DNA was evaluated using a multiplex qPCR assay tracking three distinct targets across FAM, Texas Red, and VIC channels.
 * Validation benchmark set against our laboratory's strict diagnostic cutoff (ct = 37).

### Discussion

* **Final verdict:** Yes, Tecan is a viable backup for QIAsymphony.
* **Next Steps:** Because 𝑛=7 prevents robust parametric statistical validation (p-values), we will treat this backup analysis as a qualitative validation for business continuity.

###  Tech Stack & Dependencies

* **Language:** R
* **Libraries:** tidyverse, ggplot2 (for publication-grade diagnostic plots), broom (for statistical modeling tidy-ups)


### Execution

Open your RStudio project, source the pipeline functions, and feed your quantitative dataset: 


Contact: ssulayman636@gmail.com
