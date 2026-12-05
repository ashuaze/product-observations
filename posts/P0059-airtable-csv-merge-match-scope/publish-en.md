### 1/3

1/3 One CSV row can update several Airtable records. In the CSV import extension, if multiple table records share the chosen merge value, a matching row updates them all. Choosing the match field also sets the update's reach.

https://support.airtable.com/articles/3067164948-csv-import-extension

### 2/3

2/3 Duplicates on the other side behave differently: if several CSV rows share a merge value, only the first is used. Later rows are ignored. The same duplicate key can expand an update or discard input, depending on which side it appears.

### 3/3

3/3 For one-record updates, check uniqueness in both the file and the table. If a shared key is intentional, confirm that every match should change. A useful import preview should expose both target records and ignored input rows, not just totals.

