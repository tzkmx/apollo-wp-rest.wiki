
This is a mapping of features of the upstream WordPress REST API in order to implement them through this wrapper.

GET Method (query):

Tracking issue|Argument|Required|Default|Description|Type|
--------------|--------|--------|-------|-----------|----|
[#2](https://github.com/tzkmx/apollo-wp-rest/issues/2)|page|no|1|Current page of collection|Integer|
[#2](https://github.com/tzkmx/apollo-wp-rest/issues/2)|per_page|no|10|Max items returned in results|Integer|
||categories|no|[]|Posts including specified terms in "categories" taxonomy|[Integer]|
||categories_exclude|no|[]|Posts that doesn't include the specified category terms|[Integer]|
||tags|no|[]|Posts including specified terms in "tags" taxonomy|[Integer]|
||tags_exclude|no|[]|Posts that doesn't include the specified tag terms|[Integer]|
||search|no||Results matching with a string|String|
||after|no||Entries published after date:ISO8601|String|
||before|no||Entries published before date:ISO8601|String|
||author|no|[]|Posts assigned to authors specified|[Integer]|
||author_exclude|no|[]|Posts excluding those assigned to authors|[Integer]|
||exclude|no|[]|Posts not specified in argument|[Integer]|
||include|no|[]|Just the specified in argument|[Integer]|
||offset|no||Offset results by specified number of items|Integer|
||order|no|desc|Ascending or descending order|Enum:asc\|desc|
||orderby|no|date|Object attribute to order collection|Enum:author\|date\|id\|include\|modified\|parent\|relevance\|slug\|include_slugs\|title|
||slug|no||Just posts with specified slugs|[String]|
||status|no|publish|Just posts with status in specified statuses|[Enum:publish\|future\|draft\|pending\|private\|trash\|auto-draft\|inherit\|any]|
||sticky|no||Limit results to fixed elements|Boolean|

POST method (creation mutation):

Tracking issue|Argument|Required|Default|Description|Type|
--------------|--------|--------|-------|-----------|----|
||date|no||Date to publish post, in website timezone|String|
||date_gmt|no||Date to publish post, in GMT|String|
||slug|no||Alphanumeric identifier unique for its type|String|
||status|no||Status for create object|Enum:publish\|future\|draft\|pending\|private|String|
||password|no||Password to protect reading of content and excerpt|String|
||title|no||Title for the object|Object?|
||content|no||Content|Object?|
||excerpt|no||Excerpt|Object?|
||author|no||ID of author|Integer|
||featured_media|no||ID of featured image for the post|Integer|		
||comment_status|no||Commenting available in the post|Enum:open\|closed|
||ping_status|no||Ping available to the post|Enum:open\|closed|
||format|no||Post format|Enum:standard\|aside\|chat\|gallery\|link\|image\|quote\|status\|video|\|audio|
||meta|no||Meta fields|Object?|
||sticky|no||Object must be treated as fixed|Boolean|
||template|no||Theme file used to display post|String|
||categories|no||Category terms assigned to the object|[Integer]|
||tags|no||Tag terms assigned to the object|[Integer]|
