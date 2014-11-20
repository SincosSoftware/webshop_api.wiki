# The `/customers` endpoint

Retrieve a list of customers.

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
`modified_on` | The timestamp when this user entry has been modified the last time | `string`


