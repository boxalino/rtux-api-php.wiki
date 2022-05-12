## Layout Block
In order to access the facets in your layout, the `facets_list` block must have a property name `bx-facets` with value `accessor`.
The sample is provided [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/57573551/Layout+Blocks+-+JSON+Schemas+Resource+1+-+Basis#facet_list)

## Raw structure
The facets are marked by the `bx-facets` node in your API response structure.
> Read more about the facets in response API structure in our Confluence [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference#bx-facets%3A-Facets-in-Response)

## PHP Accessor
In order to translate the JSON API response into data structure, the [Facet](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Facet.php) accessor is used as data contract.

1. It identifies the selected values on a facet `public function getSelectedValues() : array`
2. It creates the facet value into a data object as well (hierarchical or regular) `public function setValues(array $values): Facet`
3. It sorts the facet options (if configured in IA) `public function setValueorderEnums(string $valueorderEnums): Facet`


## Facet model
It is recommended to declare a `model` property on the Layout Block.
This will allow your project to work better with the facets in the response (access in layout).
A sample model is available in the [ApiFacetModelAbstract](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Content/Listing/ApiFacetModelAbstract.php)

Code-wise, it can be accessed from the block via: `$this->getModel()->getFacets()`

Optionally, the model allows you to add extra properties on the facets (ex: labels as defined in store, selected value link, remove value links, etc)