If a product is enabled for _POSM-PW_ management, that product's information page displays with _POSM_ dependent-attributes processing enabled &hellip; even if you have the overall dependent-attributes configuration disabled!  The display on the final, selectable attribute is similar to the images below when you have chosen to display both the price and the weight information.

Starting with v1.0.2 of _POSM-PW_, if a price/weight-managed product has _**multiple options**_ the plugin also &quot;manages&quot; the product's price display as the customer makes their option choices.  For the example product shown below, some of its price/weight options include a onetime-charge (all within the _Medium_ size).  When the product's information page is initially displayed, the &quot;One-time charges&quot; note is included because there is at least one option-combination that fits that condition.  When the customer chooses the _Medium_ size, that text is retained and the product's &quot;Starting at&quot; price changes to the minimum value of the currently-selected options.  When the customer next chooses the _Large_ size, that text is removed from the product's price because none of the value-related options include a onetime-charge.

| Initial Display | Medium Selected | Large Selected |
| ----- | ----- | ----- |
| ![pw_multi_initial](https://github.com/lat9/options_stock_support/assets/2685585/501737ff-ae73-418b-82ad-f907913de3bc) | ![pw_multi_premium](https://github.com/lat9/options_stock_support/assets/2685585/9aba3139-16dc-40fb-9b3f-9e1368626f8e) | ![pw_multi_value](https://github.com/lat9/options_stock_support/assets/2685585/c35727fa-756f-47c6-a2bd-f41961388f48) |


