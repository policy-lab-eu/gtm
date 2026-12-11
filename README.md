# Policy Lab Global Trade Model (Policy Lab GTM)

> **Disclaimer**
>
> The files in this repository supplement the **Policy Lab Global Trade Model (Policy Lab GTM)**, which has been developed by Policy Lab as part of the Horizon Europe project **[AMIGDALA](https://amigdalaproject.eu/)** – *Alliance for Modelling Industries towards the Green Deal's objectives and circularity*.
>
> Funded by the European Union under grant agreement No 101138534. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Health and Digital Executive Agency (HADEA). Neither the European Union nor the granting authority can be held responsible for them.

## About the Policy Lab GTM

The Policy Lab GTM projects bilateral merchandise trade between about 200 countries for more than 5,000 products, defined at the six-digit level of the Harmonized System (HS6), from 2025 to 2070 in five-year steps. It translates scenarios for the economy and the energy system into concrete trade flows: which products are traded, by whom and with whom. In AMIGDALA, it is used to assess how the green transition changes world trade, the market for environmental goods and low-carbon technologies, trade in fossil-exposed products, and the EU's comparative advantage in energy-intensive industries.

The model is a two-stage hybrid gravity–machine-learning model. In the first stage, a gravity model estimated with Poisson pseudo-maximum likelihood (PPML) projects trade between each pair of countries in each of the 96 HS2 chapters, driven by GDP, distance, a damped time trend and exporters' CO₂ emissions per capita. In the second stage, gradient-boosted trees split each chapter total into HS6 products by learning how the shares of products within their chapter evolve, so that product-level results always add up to chapter and country totals. Scenario inputs come from the other AMIGDALA models: GDP and sectoral output from EXIOMOD, and CO₂ emission pathways from TIAM-ECN. The model is trained on CEPII BACI trade data for 2012–2023 and tested on 2024.

Long-run trade projections have so far come mainly from computable general equilibrium models that describe the economy in a few dozen broad sectors, while product-level forecasts typically reach only one to a few years ahead. The Policy Lab GTM combines the strengths of both approaches. The gravity stage carries long-term growth in trade levels, which machine-learning methods cannot extrapolate, and the machine-learning stage adds the product detail that a single gravity model cannot estimate reliably. To our knowledge, it is the first model to project bilateral trade at the HS6 level over several decades, consistently with economy and energy-system scenarios. It also separates clearly what is learnt from historical data and what is imposed by the scenarios, so that each result can be traced back to its drivers.
