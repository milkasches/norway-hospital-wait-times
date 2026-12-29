# Data

The source files are not stored in this repository. Download them from FHI and save them in this folder with the same names:

| File | Content |
|---|---|
| [tid-til-tjenestestart_2.tert2026.xlsx](https://www.fhi.no/globalassets/dokumenterfiler/helseregistre/npr-kpr/ventetider-for-nedlasting/tid-til-tjenestestart_2.tert2026.xlsx) | Wait until the service starts, per hospital trust and service, 2012–2026 |
| [november2026_ventetider_henvisninger_fristbrudd.xlsx](https://www.fhi.no/globalassets/dokumenterfiler/helseregistre/npr-kpr/ventetider-for-nedlasting/november2026_ventetider_henvisninger_fristbrudd.xlsx) | Monthly waits, referrals and queue per hospital trust, 2019–2026 |

FHI replaces these files when new figures come out. If a link stops working, look on the [download page](https://www.fhi.no/he/npr/statistikk-npr/nedlasting-av-data/). Newer files will give different results.

## Main columns

| Norwegian | Name in the code | Meaning |
|---|---|---|
| Helseforetak | `hospital` | Hospital trust or hospital |
| Tjenester | `service` | Examination or treatment |
| Utredning_Behandling | `type` | Assessment or treatment |
| År, TertialNr | `year`, `tertial` | Year and four-month period (1 = Jan–Apr, 2 = May–Aug, 3 = Sep–Dec) |
| Antall ordinært avviklede | `n` | Patients who started the service |
| Gjennomsnitt tid til tjenestestart | `mean_wait` | Average days from referral to service start |
