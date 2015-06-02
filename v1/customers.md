# Customers API

## Table of contents
- [Get all customers](#get-all-customers)
- [Get one customer](#get-one-customer)
- [Quick check for changes](#quick-check-for-changes)

Appendix: [Customer data set](#customer-data-set)


## Get all customers

### Request

Retrieve a list of customers by executing a GET request: `GET /api/v1/customers`.

The following optional arguments are available:

Name | Description | Type | Default
---- | ----------- | ---- | -------
`limit` | The number of elements which shall be returned | `int` | `100`
`offset` | The offset at which the returning array starts | `int` | `0`
`since` | The earliest requested modified date (Unix timestamp) | `int` | `null`
`until` | The latest requested modified date (Unix timestamp) | `int` | `null`

### Response

The API responds with the status `200 OK` on success. The response body is a JSON object with an element `data`, which itself is an array of [customers](#customer-data-set):

```
{"data":
    [
        {<customer>},
        …
    ]
}
```


## Get one customer

### Request

Retrieve one single customer by executing a GET request: `GET /api/v1/customers/<customer_id>`.

### Response

The response status code will be `200 OK` on success. The response body is a JSON object with an element `data`, which is an array with one element, namely a [customer](#customer-data-set):

```
{"data":
    [
        {<customer>}
    ]
}
```

If no customer exists to the given customer ID, a `404 Not Found` status is returned.


## Quick check for changes

### Request

In order to make a quick check whether or not some database records have been updated recently, a HEAD request can be sent: `HEAD /api/v1/customers`.

### Response

The response header is identical to that returned by the [GET request](#get-all-customers), but the request body is omitted. This allows for a cheap check on the `Last-Modified` header field, in order to determine whether or not the data has been altered since the preceding check.


# Appendix

## Customer data set

A customer data set consists of the following fields:

Name | Description | Type
---- | ----------- | ----
`id` | The customer ID | `int`
`customer_type` | The customer type: `"private"` or `"company"` | `string`
`first_name` | The first name of the private customer (`customer_type` is `"private"`) | `string`
`company_name` | The name of the company customer (`customer_type` is `"company"`) | `string`
`contact_person` | The full name of the contact person for the company customer (`customer_type` is `"company"`) | `string`
`last_name` | The last name of the private customer (`customer_type` is `"private"`) | `string`
`address_1` | The first invoice address line | `string`
`address_2` | The second invoice address line (if any) | `string`
`postcode` | The invoice address postcode | `string`
`city` | The invoice address city | `string`
`country` | The invoice address country | `string`
`phone` | The customer’s telephone number | `string`
`organisation_no` | The organisation number, if the customer is a company (`customer_type` is `"company"`) | `string`
`e_mail` | The customer’s e-mail address | `string`
`use_delivery_address` | Whether or not a distinct delivery address shall be used | `bool`
`delivery_name` | The delivery address full name | `string`
`delivery_address_1` | The first delivery address line | `string`
`delivery_address_2` | The second delivery address line | `string`
`delivery_postcode` | The delivery address postcode | `string`
`delivery_city` | The delivery address city | `string`
`registration_date` | The customer’s registration date in format YYYY-MM-DD | `string`
`active` | Whether or not the customer is active | `bool`
`modified_on` | The timestamp (YYYY-MM-DD HH:MM:SS) when this user entry has been modified the last time | `string`