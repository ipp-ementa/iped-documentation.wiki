## Entrypoint

IPED REST API entrypoint is located at the following URI `/api`


## Functionalities

Produced functionalities can be found in the table below. Consumers can only interact directly with one collection (`schools`) as it is the root aggregator of all ipp-ementa data.

-----------

|Verb|URI|Description|
|----|---|-----------|
|GET|[/schools](restapi/schools.md)|Retrieves available schools|
|POST|[/schools](restapi/schools.md)|Creates a new school|
|GET|[/schools/:id](restapi/schools.md)|Retrieves detailed information about a school|
|GET|[/schools/:id/canteens](restapi/canteens.md)|Retrieves school available canteens|
|POST|[/schools/:id/canteens](restapi/canteens.md)|Creates a new school canteen|
|GET|[/schools/:id/canteens/:id](restapi/canteens.md)|Retrieves detailed information about a school canteen|
|GET|[/schools/:id/canteens/:id/menus](restapi/menus.md)|Retrieves available school canteen menus|
|POST|[/schools/:id/canteens/:id/menus](restapi/menus.md)|Creates a new school canteen menu|
|GET|[/schools/:id/canteens/:id/menus/:id](restapi/menus.md)|Retrieves detailed information about a school canteen menu|
|GET|[/schools/:id/canteens/:id/menus/:id/dishes](restapi/dishes.md)|Retrieves available school canteen menu dishes|
|GET|[/schools/:id/canteens/:id/menus/:id/dishes/:id](restapi/dishes.md)|Retrieves detailed information about a school canteen menu dish|