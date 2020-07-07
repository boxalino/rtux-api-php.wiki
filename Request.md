
# The [REQUEST component](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Request)

The main elements of a request are:

1. The [_**Request Definition Interface**_](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/RequestDefinition.php) is the data contract for the *request*: it describes the properties required for the request. Based on the context of the request, there the following definitions:
* [autocomplete request definition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Definition/AutocompleteRequestDefinition.php)
* [item request definition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Definition/ItemRequestDefinition.php)
* [listing request definition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Definition/ListingRequestDefinition.php)
* [search request definition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Definition/SearchRequestDefinition.php)

The parameter are divided in: [facet, filter, header, item, sorting and user-defined](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Request/Definition).

2. The [_**Request Context Interface**_](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Request/Context) is using the matching _request definition interface_ . As a base on how the elements are integrated, [the abstract classes](https://github.com/boxalino/rtux-api-php/tree/master/src/Framework/Request) can be re-used&redefined within custom projects.

3. The _request context interface_ is using a **__Request Transformer Interface__** DI that processes the request and updates the properties on the _request definition interface_ (as seen [here](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/RequestTransformerAbstract.php))

