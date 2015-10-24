This is the main module containing all of the methods for you geolocating needs.

This page is a work in progress. 

## Methods
### <a name="get_full_response"></a>get_full_response
Gets the full JSON response, useful for getting multiple pieces of data in a single request.

#### Arguments
* `ip` (`String`) The IP to get data for.

#### Return
* `JSON` A parsed JSON object containing the response.

### <a name="request_successful?"></a>request_successful?
Gets whether the request failed or not.

#### Arguments
* `response` (`String`) The response body (gotten by [get_full_response](#get_full_response)) to check.

#### Return
* `Boolean` True if successful, false if errored.

### country
Gets the country data for the IP.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `Hash` A hash containing data formatted as `{ :name => 'United States', :code => 'US' }`

### region
Gets the region data for the IP. For many countries, this is equivalent to a state.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
A hash containing data formatted as `{ :name => 'Oregon', :code => 'OR' }`

### city
Gets the city name for the IP.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `String` The name of the city that the IP is located in.

### zip
Gets the zip code for the IP.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `Int` The zip code that the IP is located in.

### ll
Gets the latitude and longitude for the IP. `ll` stands for `latitude, longitude`, in case you could not figure that out.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `Array` Array of `Float`s, formatted as `[lat, lon]`

### timezone
Gets the timezone that the IP's location is in.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `String` The timezone (UTC, PST, etc.) that the IP is in.

### isp_name
Gets the name of the IP's Internet Service Provider.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `String` The ISP name, such as `Comcast Cable`.

### organization_name
Gets the name of the IP's organization. For most people, this is identical to their ISP name.

#### Arguments
See [get_full_response](#get_full_response)

#### Return
* `String` The organization name, such as `Google`.

## Private methods
### error
Gets the error message from a response.

#### Arguments
See [request_successful?](#request_successful?)

#### Return
* `String` The error message.
* `Nil` Nil if there was no error message to begin with.