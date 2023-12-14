Our portal is a little Frankenstein: we use framework and utilities as we see fit for the job (and as we like them ;-).

We have:

* embedded maps from Observable notebooks:
  1. [CO2 Emissions Year-to-date](https://observablehq.com/@espinielli/year-to-date-co2-emissions-variation-per-state) (embedded [here](https://ansperformance.eu/efficiency/emissions)): it needs to get a new `y2d_co2.csv` as 'Replace file' in File attachment. Use the script `aiu-portal/tree/master/R/co2_emissions.R`
  1. [CO2 Emissions Month-on-month vs 2019](https://observablehq.com/@espinielli/co2-emissions-variation-per-state) (embedded [here](https://ansperformance.eu/efficiency/emissions)): it needs to get a new `mom_co2.csv` as 'Replace file' in File attachment. Use the script `aiu-portal/tree/master/R/co2_emissions.R`
  1. [CRCO Route charges rates]() (embedded [here](https://www.eurocontrol.int/ServiceUnits/Dashboard/EnRouteUnitRatesInForce.html)): the data is fetched directly from the Agency URL where it is published, thanks to a naming convention agreed with CRCO.
     The URL is something like `https://www.eurocontrol.int/sites/default/files/2023-12/ur-2023-12.txt` for December 2023.
  1. [Map of European ANSPs (ACE)](https://observablehq.com/@espinielli/ansps-ace) (embedded [here](https://www.eurocontrol.int/ACE/ACE-Home.html)): it needs to get a new `factsheets.csv` as 'Replace file' in File attachment.
* PowerBI dashboards
* Google Studio dashboards
* Plots driven by data in Google sheets
