If you've installed the [Products' Options' Stock Manager — Price/Weight](https://vinosdefrutastropicales.com/index.php?main_page=product_info&cPath=2_7&products_id=60) extension for _POSM_, some of the site's admin pages' displays are altered.

## Catalog :: Categories / Products
When you have enabled _POSM-PW_ to manage the price and weight of a product's option-combinations, the admin-level product-entry screen no longer accepts a price or weight entry for that product.  Instead, the price and weight input fields are each replaced by a button that links you to the _Catalog :: Manage Options' Stock_ page for that product.

![product_price_entry](https://github.com/lat9/options_stock_support/assets/2685585/e0cb87a0-7fb5-4543-9d77-21b0ba82cc99)

![product_weight_entry](https://github.com/lat9/options_stock_support/assets/2685585/4fb7755e-bb74-4b97-a396-21a77959351f)

## Catalog :: Manage Options' Stock
_POSM-PW_ modifies the display of this tool, adding columns where you can specify the option-combinations' price, weight and, starting with v1.1.0, quantity-discount information, as shown in the following screenshot. The price/weight information is managed on a product-by-product basis.  Checking the box to enable the management for the current product causes the price/weight columns within the tool's display to also be enabled.

The _POSM-PW_ quantity-discount values are entered in a manner similar to that used in the standard Zen Cart&reg; _Attributes Controller_'s &quot;Attributes Qty Price Discount&quot; field. Let's say that you enter: `1:1.00,3:0.75,5:0.50` for one of your option-combination's _Discounts_ fields.  That will result in the following final price structure for that product variant, depending on the quantity purchased:
| | | | |
| ---- | ---- | ---- | ---- |
| Qty | 1 | 2-3 | 4+ |
| Price | 1.0.0 | 0.75 | 0.50 |

_**Note:**_ When the price/weight management is enabled for a product, the product's store-side information page is displayed using the _POSM_ dependent-attributes handling &mdash; even if you have set the base plugin to disable that feature.

![options_stock_main_initial](https://github.com/lat9/options_stock_support/assets/2685585/6f711c4b-fdd9-4ba9-b117-a75e0f60c930)

## Catalog :: Options' Stock &mdash; View All
_POSM-PW_ also modifies the display of this tool to enable the entry of products' option-combinations' prices and weights. You can update these fields only if you have checked the check-box next to the associated product's name, indicating that the product is to be price-weight-managed.

![options_stock_view_all](https://github.com/lat9/options_stock_support/assets/2685585/e474ae88-81b5-4460-be95-cd5738834ffb)


