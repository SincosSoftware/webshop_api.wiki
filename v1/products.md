# Products API

## Table of contents
- [Get all products](#get-all-products)
- [Get one product](#get-one-product)
- [Quick check for changes](#quick-check-for-changes)

Appendix: [Product data set](#product-data-set)


## Get all products

### Request

Retrieve a list of products by executing a GET request: `GET /api/v1/products`.

The following optional arguments are available:

Name | Description | Type | Default
---- | ----------- | ---- | -------
`limit` | The number of elements which shall be returned | `int` | `100`
`offset` | The offset at which the returning array starts | `int` | `0`
`since` | The earliest requested modified date (Unix timestamp) | `int` | `null`
`until` | The latest requested modified date (Unix timestamp) | `int` | `null`

The `flat` argument may be passed as HTTP query parameter and controls the type of product ID which is used. When omitted or set to `false`ish values, the ‘hierarchical’ product IDs are used, i.e. all product variants share the same ID. When set to `true`ish values, the ‘flat’ product IDs are used, which assign each product variant an own ID.


### Response

The API responds with the status `200 OK` on success. The response body is a JSON object with an element `data`, which itself is an array of [products](#product-data-set):

```
{"data":
    [
        {<product>},
        …
    ]
}
```


## Get one product

### Request

Retrieve one single product by executing a GET request: `GET /api/v1/products/<product_id>`.

The `flat` argument may be passed as HTTP query parameter and controls the type of product ID which is used. When omitted or set to `false`ish values, the ‘hierarchical’ product IDs are used, i.e. all product variants share the same ID. When set to `true`ish values, the ‘flat’ product IDs are used, which assign each product variant an own ID.


### Response

The response status code will be `200 OK` on success. The response body is a JSON object with an element `data`, which is an array with one element, namely a [product](#product-data-set):

```
{"data":
    [
        {<product>}
    ]
}
```

If no product exists to the given product ID, a `404 Not Found` status is returned.


## Quick check for changes

### Request

In order to make a quick check whether or not some database records have been updated recently, a HEAD request can be sent: `HEAD /api/v1/products`.


### Response

The response header is identical to that returned by the [GET request](#get-all-products), but the request body is omitted. This allows for a cheap check on the `Last-Modified` header field, in order to determine whether or not the data has been altered since the preceding check.


# Appendix

## Product data set

A product data set consists of the following fields:

Name | Description | Type | Note
---- | ----------- | ---- | ----
`id` | The product ID | `int` |
`unique_product_id` | The unique product ID | `int` | Only present if `?flat=1`
`category` | The category name the product is sorted into | `string` |
`name` | The name of the product | `string` |
`variant` | A human readable string describing the variant (attribute combination), e.g. ‘Size: M, Colour: Red’ | `string` | Only present if `?flat=1`
`article_no` | The article number | `string` |
`ean_code` | The EAN code | `string` |
`summary` | A short description of the product | `string` |
`description` | The long description of the product | `string` |
`buying_price` | The buying price. Two decimals precision | `float` |
`price` | The price to which the product normally is sold. Two decimals precision | `float` |
`sales_price` | The reduced price to which the product is sold at the sales. Two decimals precision | `float` |
`weight` | The weight in kilograms. Three decimals precision | `float` |
`length` | The length in centimeters | `int` |
`height` | The height in centimeters | `int` |
`width` | The width in centimeters | `int` |
`volume` | The volume in litres / cubic decimetres | `int` |
`image` | The URL to the product image | `string` |
`link` | The URL to the product detail page | `string` |
`additional_text` | An additional text to the product description | `string` |
`active` | Whether or not this product is active in the shop | `bool` |
`stock` | The quantity in the stock | `int` |
`vat` | The percentage of value added tax for this product. Two decimals precision | `float` |
`modified_on` | The timestamp (YYYY-MM-DD HH:MM:SS) when this product has been modified the last time | `string` |
`attributes` | An associative array of attributes with the attribute name as key, and a list (array) of all possible qualities as value. E.g. `{"Size": ["S", "M", "L", "XL"], "Colour": ["Black", "White", "Red"]}` | `object` | Only present if `?flat=0`