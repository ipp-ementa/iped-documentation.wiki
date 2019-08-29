## Entrypoint

IPED REST API entrypoint is located at the following URI `/api`


## Functionalities

Produced functionalities can be found in the table below. Consumers can only interact directly with one collection (`schools`) as it is the root aggregator of all ipp-ementa data.

-----------

|Verb|URI|Description|
|----|---|-----------|
|GET|[/schools](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/schools.md#available-schools)|Retrieves available schools|
|POST|[/schools](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/schools.md#create-a-new-school)|Creates a new school|
|GET|[/schools/:id](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/schools.md#detailed-school-information)|Retrieves detailed information of a school|
|GET|[/schools/:id/canteens](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/canteens.md#available-canteens)|Retrieves school available canteens|
|POST|[/schools/:id/canteens](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/canteens.md#create-a-new-canteen)|Creates a new school canteen|
|GET|[/schools/:id/canteens/:id](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/canteens.md#detailed-canteen-information)|Retrieves detailed information of a school canteen|
|GET|[/schools/:id/canteens/:id/menus](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/menus.md#available-menus)|Retrieves available school canteen menus|
|POST|[/schools/:id/canteens/:id/menus](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/menus.md#create-a-new-menu)|Creates a new school canteen menu|
|GET|[/schools/:id/canteens/:id/menus/:id](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/menus.md#detailed-menu-information)|Retrieves detailed information of a school canteen menu|
|GET|[/schools/:id/canteens/:id/menus/:id/dishes](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/dishes.md#available-dishes)|Retrieves available school canteen menu dishes|
|GET|[/schools/:id/canteens/:id/menus/:id/dishes/:id](https://github.com/ipp-ementa/iped-documentation/blob/master/documentation/rest_api/dishes.md#detailed-dish-information)|Retrieves detailed information of a school canteen menu dish|

-----------

Functionalities that produce data (POST) require the following header to be set before consuming the respective functionality.

-----------

|Header|Description|
|------|-----------|
|Authorization: Basic|A string with an authorization key distributed by IPEA|