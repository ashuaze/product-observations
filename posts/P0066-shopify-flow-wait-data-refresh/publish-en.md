### 1/3

1/3 A store adds a product without a photo, then uploads one while an automation waits. Should the product still get a “missing photo” tag? The answer depends on who will use the tag and what they need it to tell them.

### 2/3

2/3 Shopify Flow’s template waits, then checks for an image. Flow refreshes store data after Wait. If the refreshed record has an image, the template skips the tag. That fits a cleanup list.
https://help.shopify.com/en/manual/shopify-flow/reference/actions/wait

### 3/3

3/3 A report on how often products are created without photos needs a record of their state at creation. Test both jobs with one product. Add a photo during the wait. The cleanup list should stay clear, and the report should still count the case.
