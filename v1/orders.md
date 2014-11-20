# The `/orders` endpoint

Retrieve a list of orders.

Arguments for pagination and/or time based pagination are available.


## Arguments

Name | Description | Type | Default
---- | ----------- | ---- | -------
`limit` | The number of elements which are returned | `int` | `100`
`offset` | The offset at which the returning array starts | `int` | `0`
`since` | The earliest requested modified date | `int` | `null`
`until` | The latest requested modified date | `int` | `null`


## Fields

Name | Description | Type
---- | ----------- | ----
`order_no` | The order number | `string`
`customer_id` | The ID of the customer who has placed this order | `int`
`customer_comment` | The comment the customer has attached to the order | `string`
`status` | The order status. `"received"`, `"in process"` or `"sent"` | `string`
`order_date` | The date the order was placed. Format YYYY-MM-DD | `string`
`order_time` | The time the order was placed. Format HH:MM:SS (24-hour notation) | `string`
`sent_date` | The date the order was sent. Format YYYY-MM-DD | `string`
`payment_method` | The payment method. Norwegian names, customised to Norwegian circumstances | `string`
`payment_addition` | The amount of an addition to the payment. Two decimals precision | `float`
`shipping_costs` | The shipping costs. Two decimals precision | `float`
`shipping_svalbard` | The costs for shipping to Svalbard. Two decimals precision | `float`
`vat` | The percentage of value added tax. Two decimals precision | `float`
`addition_vat` | The percentage of value added tax for the addition to the payment. Two decimals precision | `float`
`effected` | Whether or not the order has been effected | `bool`
`transaction_no` | The transaction number to identify the payment in some payment methods | `string`
`invoice_no` | The invoice number | `int`
`paid` | Whether or not the order has been completely paid | `bool`
`deleted` | Whether or not the order has been deleted | `bool`
`deletion_date` | The date when the order was deleted. Format YYYY-MM-DD | `string`
`deleted_by` | The person who has deleted the order. `"customer"` or some name | `string`
`effecting_date` | The date when the order has been effected. Format YYYY-MM-DD | `string`
`gift_card` | Whether or not a gift card is used in the payment of the order | `bool`
`shop_comment` | The comment the shop has attached to the order | `string`
`blocked` | Whether or not the order is blocked | `bool`
`tripletex_sent` | Whether or not the order has been sent to the Tripletex accounting software | `bool`
`rest` | Whether or not the order has been *partially* sent | `bool`
`currency` | The currency the order’s amounts are given in. Three letter code (ISO 4217) | `string`
`exchange_rate` | The exchange rate of the order’s currency in relation to NOK, at the time the order was placed. Two decimals precision | `float`
`total_amount_gross` | The gross total amount of the order. Two decimals precision | `float`
`total_vat` | The total value added tax due. Two decimals precision | `float`
`modified_on` | The timestamp when this order has been modified the last time | `string`




## Edge points


### `order_lines`


Order lines contained in this order

Each order line specifies a bought product. It contains the following fields: 

- `id` (the order line ID) 

- `product_id` (the product ID) 

- `product_name` (the product name) 

- `quantity` (how many products of this type have been ordered) 

- `piece_price` (the price for one product) 

- `sent` (whether or not this order line has been sent) 

- `sent_date` (when this order line has been sent, YYYY-MM-DD) 

- `tracking_number` (the tracking number for the shipment which contains this order line) 

- `vat` (the VAT percentage, 2 decimals) 

- `blocked` (whether or not the order line is blocked) 

- `extra_field` (extra information about the product) 

- `extra_price` (the amount of poss. extra costs, 2 decimals) 

- `discount` (the amount of discount, 2 decimals) 

- `total_amount_gross` (the gross total amount this order line costs, 2 decimals) 

- `total_vat` (the total VAT amount for this order line, 2 decimals) 

- `attributes` (array of attributes; the attribute name as key, the actual quality as value; e.g. `[[Size] => 'M', [Colour] => 'Black']`)