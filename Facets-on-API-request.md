Facets can be part of the API request or configured with the "**force include**" option in Boxalino`s Intelligence Admin.

### Facet Definition 
In the rtux-api-php library, there is a [FacetDefinition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Parameter/FacetDefinition.php) helper that will assist in adding facets to the API request:
1. generic facets [`public function add()`](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Parameter/FacetDefinition.php#L82)
2. range facets (with selected values) [`public function addRange()`](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Parameter/FacetDefinition.php#L52)
3. generic facet with selected values [`public function addWithValues()`](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/Parameter/FacetDefinition.php#L34)

> Read the Confluence documentation on API structure for facets [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference#Facets-Request-Parameters)


### Add selected facets from URL / request
The base context for facet-views is the [ListingContextAbstract](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/ListingContextAbstract.php) sample.

> As a rule, only store product properties & Boxalino properties must be allowed as facets in the API request. For this purpose, when parsing the request - there is a check on the URL parameters which can be set as facets and which not.

### Range facets
Range properties are defined on a project base (ex: discountedPrice, rating, etc).
These properties must be manually configured in Intelligence Admin (due to specific required options)
In the [ListingContextAbstract](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/ListingContextAbstract.php#L31) they are added directly in the API request if there is a value selected.

### Categories
In the Boxalino ecosystem, "categories" are a facet that must be part of the API request (if so desired). It is done so [here](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/ListingContextAbstract.php#L32). **It never has a selected value!**

"category_id" is the facet that acts as a selector for "categories". In the URL would appear as <prefix>_category_id (<prefix> being bx, api, or other option as configured) (ex: <link>&bx_category_id=46).

When there is a selected category ID as facet, in the API request there will be:
- a selected facet for "category_id"
- the "categories" facet request

### Selected facets
The facets with are store properties or have the Boxalino (configured) prefix, can be added as selected facets (as seen [here](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/ListingContextAbstract.php#L30) ).

Selected values are added as a list of string values.


