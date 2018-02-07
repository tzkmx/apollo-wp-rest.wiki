
This is a mapping of features of the upstream WordPress REST API in order to implement them through this wrapper.

GET Method:

Argument|Required|Default|Description|Type|Tracking issue
--------|--------|-------|-----------|----|--------------
page|no|1|Current page of collection|Integer|#2
per_page|no|10|Max items returned in results|Integer|#2
search|no||Results matching with a string|String|
after|no||Entries published after date:ISO8601|String|
before|no||Entries published before date:ISO8601|String|
author|no|[]|Posts assigned to authors specified|[Integer]|
author_exclude|no|[]|Posts excluding those assigned to authors|[Integer]|
exclude|no|[]|Posts not specified in argument|[Integer]|
include|no|[]|Just the specified in argument|[Integer]|
offset|no||Offset results by specified number of items|Integer|
order|no|desc|Ascending or descending order|Enum:asc\|desc|
orderby|no|date|Object attribute to order collection|Enum:author\|date\|id\|include\|modified\|parent\|relevance\|slug\|include_slugs\|title|
slug|no|Just posts with specified slugs|[String]|
status|no|publish|Just posts with status in specified statuses|[Enum:publish\|future\|draft\|pending\|private\|trash\|auto-draft\|inherit\|any]|
categories|no|[]|Posts including specified terms in "categories" taxonomy|[Integer]|
categories_exclude|no|[]|Posts that doesn't include the specified category terms|[Integer]|
tags||no|[]|Posts including specified terms in "tags" taxonomy|[Integer]|
tags_exclude|no|[]|Posts that doesn't include the specified tag terms|[Integer]|
sticky|no||Limit results to fixed elements|Boolean|

