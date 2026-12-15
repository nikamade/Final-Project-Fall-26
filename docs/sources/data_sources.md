# Data Sources Documentation

**Project: Consumer Product Safety and Childhood Injuries in the United States, 2025**

### NEISS 2025

**Source:** U.S. Consumer Product Safety Commission (CPSC)

**File:** `neiss2025.csv`

I used this dataset to identify products associated with childhood injuries, common injury diagnoses, injured body parts, and injury patterns across age groups. I also used it for predictive modeling.

**Link:** https://www.cpsc.gov/Research--Statistics/NEISS-Injury-Data

### Product Recalls 2025

**Source:** U.S. Consumer Product Safety Commission (CPSC)

**File:** `product_recalls_download-1790116204.csv`

I used this dataset to analyze recall hazards, monthly recall trends, and hazards by country of manufacture. I analyzed this dataset separately because it did not provide enough child-specific information.

**Link:** https://www.cpsc.gov/Recalls

### Census Population 2025

**Source:** U.S. Census Bureau

**File:** `nc-est2025-syasexn-census-population2025.csv`

I used this dataset to calculate estimated injury rates per 100,000 children across different age groups.

**Link:** https://www.census.gov/programs-surveys/popest.html

### NEISS Codes

**Source:** U.S. Consumer Product Safety Commission (CPSC)

**File:** `neiss_codes.csv`

I used this file to match product codes with product names.

**Link:** https://www.cpsc.gov/Research--Statistics/NEISS-Injury-Data

### Data Organization

- `data/raw`: Main original NEISS dataset.
- `data/external`: Additional datasets and NEISS codes.
- `data/processed`: Cleaned datasets used for analysis and predictive modeling.
