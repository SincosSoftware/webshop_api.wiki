# The `/products` endpoint

Retrieve a list of products.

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
`id` | The product ID | `int`
`category` | The category name the product is sorted into | `string`
`name` | The name of the product | `string`
`article_no` | The article number | `string`
`ean_code` | The EAN code | `string`
`summary` | A short description of the product | `string`
`description` | The long description of the product | `string`
`buying_price` | The buying price. Two decimals precision | `float`
`price` | The price to which the product normally is sold. Two decimals precision | `float`
`sales_price` | The reduced price to which the product is sold at the sales. Two decimals precision | `float`
`weight` | The weight in kilograms. Three decimals precision | `float`
`length` | The length in centimeters | `int`
`height` | The height in centimeters | `int`
`width` | The width in centimeters | `int`
`volume` | The volume in litres / cubic decimetres | `int`
`additional_text` | An additional text to the product description | `string`
`active` | Whether or not this product is active in the shop | `bool`
`stock` | The quantity in the stock | `int`
`vat` | The percentage of value added tax for this product. Two decimals precision | `float`
`modified_on` | The timestamp when this product has been modified the last time | `string`




## Edge points


### `attributes`


Attributes that can be chosen on the product.

This is an array with the attribute name as key, and a numeric array listing all possible qualities as value. 

E.g. `[[Size] => ['S', 'M', 'L', 'XL'], [Colour] => ['Black', 'White']]`