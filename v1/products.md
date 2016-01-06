# Products API

## Table of contents
- [Get all products](#get-all-products)
- [Get one product](#get-one-product)
- [Get one product by filter](#get-one-product-by-filter)
- [Get a product image](#get-a-product-image)
- [Quick check for changes](#quick-check-for-changes)
- [Insert a product](#insert-a-product)
- [Update a product](#update-a-product)
- [Replace a product](#replace-a-product)
- [Upload a product image](#upload-a-product-image)
- [Delete a product](#delete-a-product)
- [Delete product images](#delete-product-images)

Appendix: [Product resource](#product-resource)


## Get all products

### Request

Retrieve a list of products by executing a GET request: `GET /api/v1/products`.

The following optional arguments are available and are supposed to be appended as URI segments, in the shown order:

Name | Description | Type | Default
---- | ----------- | ---- | -------
`limit` | The number of elements which shall be returned | `int` | `100`
`offset` | The offset at which the returning array starts | `int` | `0`
`since` | The earliest requested modified date (Unix timestamp) | `int` | `null`
`until` | The latest requested modified date (Unix timestamp) | `int` | `null`

The `flat` argument may be passed as HTTP query parameter and controls the type of product ID which is used. When omitted or set to `false`ish values (`0`, `""`, `"false"`), the ‘hierarchical’ product IDs are used, i.e. all product variants share the same ID. When set to `true`ish values (`1`, `"true"`), the ‘flat’ product IDs are used, which assign each product variant an own ID.


### Response

#### Success

The API responds with the status `200 OK` on success. The response body is a JSON object with an element `data`, which itself is an array of [products](#product-resource):

```
{"data":
    [
        {
            "id": 123,
            "name": "T-shirt",
            …
        },
        {
            "id": 124,
            "name": "Jeans",
            …
        },
        …
    ]
}
```

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.



## Get one product

### Request

Retrieve one single product by executing a GET request: `GET /api/v1/products/<product_id>`.

The `flat` argument may be passed as HTTP query parameter and controls the type of product ID which is used. When omitted or set to `false`ish values (`0`, `""`, `"false"`), the ‘hierarchical’ product IDs are used, i.e. all product variants share the same ID. When set to `true`ish values (`1`, `"true"`), the ‘flat’ product IDs are used, which assign each product variant an own ID.


### Response

#### Success

The response status code will be `200 OK` on success. The response body is a JSON object with an element `data`, which is an array with one element, namely a [product](#product-resource):

```
{"data":
    [
        {
            "id": 123,
            "name": "T-shirt",
            …
        }
    ]
}
```

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if the product ID does not exist.



## Get one product by filter

### Request

Retrieve a product by its article number or EAN code by adding the filter as query parameter to the GET request URL: `GET /api/v1/products?filter[<filter_field>]=<filter_value>`. Replace `<filter_field>` with either `article_no` or `ean_code`, and `<filter_value>` with the respective article number or EAN code you want to search for.

You may use other query parameters (eg. `flat`) as usual, in addition to the filter.

Note that this function returns at most one product. If multiple products should share the same article number (or EAN code, respectively), the API will respond with a `404` error.


### Response

#### Success

On success, the status code is `200 OK`. The response body is a JSON object with an element `data`, which is an array with one element, namely a [product](#product-resource) (see section [Get one product](#get-one-product)).


#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if zero or more than one product with appropriate data are found.



## Get a product image

### Request

Retrieve a product image by sending a GET request: `GET /api/v1/products/<product_id>/images/<position>`.

### Response

#### Success

On success, the status code is `200 OK`. The response body contains the binary image data.

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if the product ID does not exist or the image position is outside the actual image sequence range.



## Quick check for changes

### Request

In order to make a quick check whether or not some database records have been updated recently, a HEAD request can be sent: `HEAD /api/v1/products[/<product_id>]`.


### Response

The response header is identical to that returned by the respective GET requests (see [Get all products](#get-all-products) and [Get one product](#get-one-product)), but the request body is omitted. This allows for a cheap check on the `Last-Modified` header field in order to determine when the data has been altered lately.



## Insert a product

### Request

Create a new product in the webshop by executing a POST request: `POST /api/v1/products`. Enclose the product details as JSON object in the request message body. For available fields see the [product resource](#product-resource). Note that a product must belong to a category, so the `category` field is mandatory.

*Note:* This function behaves as if the parameter `flat` was implicitly set to `true`, i.e. each product resource denotes a *variant* of a superordinate “main” product.

Each variant has to be created in a separate JSON object. It is *not* possible to bulk-set arrays of attributes in one and the same JSON object. To group together several product variants under one main product, use the `id` field. Set it to an existing product ID to add the resource as variant to this product, and leave it empty if you want to create both a new product and a new variant.

Example:
```
POST /api/v1/products HTTP/1.1
Host: yourwebshop.com
Content-Type: application/json

{
    "id":42,
    "category":"T-shirts",
    "name":"Shirt No. 1",
    …
    "attributes":{
        "Size":"M",
        "Colour":"Red"
    }
}
```

### Response

#### Success

When the product has been created successfully, the API sends the `201 Created` response code. In addition, the HTTP header field `Location` contains a link to this resource, which can be used in e.g. a following GET request.

Example:
```
HTTP/1.1 201 Created
Date: Sat, 17 May 2014 12:00:00 GMT
Server: Apache/2.4.12 (Ubuntu)
Location: http://yourwebshop.com/api/v1/products/1234
Content-Length: 0
Content-Type: text/html
```

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`415 Unsupported Media Type` is returned if the product data is not valid JSON, or the `Content-Type` request header is missing.



## Update a product

### Request

Update specific fields in a product by executing a PATCH request: `PATCH /api/v1/products/<product_id>`. Enclose the new data as JSON object in the request message body. For available fields see the [product resource](#product-resource).

Example:
```
PATCH /api/v1/products/1234 HTTP/1.1
Host: yourwebshop.com
Content-Type: application/json

{
    "name":"New name",
    "article_no":"9876-ABC-new"
}
```

### Response

#### Success

When the product has been updated successfully, the API sends the `204 No Content` response code. The response body is empty.



#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if the product ID does not exist.

`415 Unsupported Media Type` is returned if the product data is not valid JSON, or the `Content-Type` request header is missing.



## Replace a product

### Request

Replace a complete product by executing a PUT request: `PUT /api/v1/products/<product_no>`. Enclose the new data as JSON object in the request message body. Note that *each* of a [product’s fields](#product-resource) must be present.

Example:
```
PUT /api/v1/products/1234 HTTP/1.1
Host: yourwebshop.com
Content-Type: application/json

{
    "category":"T-shirts",
    "name":"New name",
    "article_no":"9876-ABC-new",
    "ean_code":"98765432",
    […]
    "attributes":{
        "Size":["XS","S","M","L","XL","XXL"],
        "Colour":["Red","White","Blue","Black"]
    }
}
```

### Response

#### Success

When the product has been replaced successfully, the API sends the `204 No Content` response code. The response body is empty.

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if the product ID does not exist.

`409 Conflict` is returned if the [product resource](#product-resource) is not complete.

`415 Unsupported Media Type` is returned if the product data is not valid JSON, or the `Content-Type` request header is missing.



## Upload a product image

### Request

Upload a product image by executing a POST request: `POST /api/v1/products/<product_id>/images[/<position>]`. Be sure to include the `Content-Length` (bytes) and `Content-Type` headers. Send the binary image data in the request body.

The optional `position` URI segment controls at which position in the image sequence the new image is inserted. Position 1 denotes the main product image, all the following ones are supplementary images. The existing images from the insertion point onwards will be moved backwards by one place. No image will be deleted. If `position` is not set or greater than the actual number of images, the uploaded image is appended to the end.

Example:
```
POST /api/v1/products/1234/images/1 HTTP/1.1
Host: yourwebshop.com
Content-Length: 333444
Content-Type: multipart/form-data

<the binary image data>
```

### Response

#### Success

When the product image has been uploaded successfully, the API responds with a `201 Created` status. The `Location` header contains a link to this newly generated resource. The body is empty.

Example:
```
HTTP/1.1 201 Created
Date: Sat, 17 May 2014 12:00:00 GMT
Server: Apache/2.4.12 (Ubuntu)
Location: http://yourwebshop.com/api/v1/products/1234/images/1
Content-Length: 0
Content-Type: text/html
```

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`413 Request Entity Too Large` is returned if the file size exceeds the limit the server is willing to accept. In this case, the response body will contain the maximum allowed file size.



## Delete a product

### Request

Delete a product and all data associated with it (images, statistics, etc.) by executing a DELETE request: `DELETE /api/v1/products/<product_id>`. *Note that this action is irreversible!*

### Response

#### Success

When all data has been removed, a `200 OK` status code is returned.

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if the product ID does not exist.



## Delete product images

### Request

Delete an image (or all images) from a product by executing a DELETE request: `DELETE /api/v1/products/<product_id>/images[/<position>]`. If the `position` parameter is not set, all product images are deleted. If set, only the image at the given position in the image sequence is removed, and the position of every subsequent image is decreased by 1. *Note that the image is both unlinked from the product and the image file is actually deleted from the webshop file system.*

### Response

#### Success

After having successfully removed the image, a `200 OK` status code is returned.

#### Failure

`400 Bad Request` is returned if the request URI contains too many or malformed segments.

`404 Not Found` is returned if the product ID does not exist or the image position is outside the actual image position range.



# Appendix

## Product resource

A product resource consists of the following fields:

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