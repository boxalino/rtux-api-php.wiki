# The [Response Component](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Response)

The Boxalino API response is of type JSON.
With the use of a [hydrator](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/ResponseHydratorTrait.php) the JSON response is transformed into a [ResponseDefinitionInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/ResponseDefinitionInterface.php) object.

With the use of an [AccessorHandlerInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Util/AccessorHandlerInterface.php) it iterates recursively through all the levels of the response and applies the configured accessor types for models (as seen in [accessor.xml](https://github.com/boxalino/rtux-api-php/blob/master/src/Resources/config/accessor.xml) )

At the moment of release, there are the following response accessors used for the Layout Blocks:
1. bx-sort       : transforms the response [sorting](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Sort.php) 
2. bx-pagination : model for the response [pagination](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Pagination.php)
3. bx-hit        : model for the returned item/entity [product/blog](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Hit.php) match (the properties are read as they exist)
4. bx-acQuery    : the model for [autocomplete suggestion](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/AcQuery.php)
5. bx-facet      : a [facet](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Facet.php) model; it recursively generates the list of values/facetValue elements;
6. facetValue    : the model for the [facet option](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/FacetValue.php) ;
7. blocks        : the [block definition](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Block.php)
8. bx-facets     : the [facets collection interface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/AccessorFacetModelInterface.php) that processes the facets as a collection
9. bx-hits       : definition to manage the a collection (products/blogs/etc) 
10.bx-acQueries  : definition to manage the list of autocomplete textual suggestions


Within the repository are available [abstract context definition and listing elements](https://github.com/boxalino/rtux-api-php/tree/master/src/Framework/Content) that can be integrated in client project if they fit their strategy.

