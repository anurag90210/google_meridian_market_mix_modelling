# Data

`mmm_modelling_data_v2.csv` is **dummy data**. It does not describe a real company, so the results in this repository are not findings about a real business.

To run the notebook on your own data, supply a CSV with the same columns, or edit the `CHANNELS` map in section 3.1 of the notebook.

- **Grain:** one row per week, national level
- **Period used:** 156 weeks starting on Mondays, 5 January 2015 to 25 December 2017
- **Missing values:** none

| Columns | Meaning |
|---|---|
| `date` | Monday of each week |
| `sales` | Weekly revenue, the outcome being modelled |
| `control_store_count` | Number of stores |
| `control_gdp_growth` | GDP growth |
| `competitor` | Competitor activity; the file does not state its unit |
| `promo_new`, `promo_mayday`, `promo_springbank`, `promo_gxd`, `promo_ss`, `promo_pricesnap` | Promotion calendar, 1 when on. Exactly one is on in every week |
| `media_<channel>_spd` | Weekly spend |
| `media_<channel>_input` | Weekly media activity, such as impressions, ratings or volume |
| `media_crm_input` | CRM volume. It has no spend column, so the model treats it as unpaid media |

The 15 paid channels are `tv`, `print`, `magazine`, `radio`, `digradio`, `ooh`, `cinema`, `doordrops`, `inserts`, `vouchers`, `vod`, `brandsearch`, `gensearch`, `display` and `paidsocial`.

The file does not state a currency. The notebook labels amounts as GBP because the promotion calendar includes UK bank holidays (May Day and Spring Bank).
