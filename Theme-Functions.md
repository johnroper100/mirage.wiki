## Get Pages

### Function

`getPages($collection, $numEntries, $sort = ["created" => "desc"])`

### Input(s)

**$collection**: The ID of a collection as defined in the theme config.

**$numEntries**: The number of returned items. If this is set to `0` then all items will be returned.

**$sort**: The way to sort the returned entries. The available fields to sort by are:

* `_id`
* `title`
* `created`
* `edited`

Sort can be one or multiple fields: `["created" => "asc", "title" => "desc"]`

### Return Value(s)

This function returns an array of pages.

## Get Menu Items

### Function

`getMenuItems($menuID)`

### Input(s)

**$menuID**: The ID of a menu as defined in the theme config.

### Return Value(s)

This function returns an array of menu items.

## Get Media

### Function

`getMedia($mediaID)`

### Input(s)

**$mediaID**: The ID of a media item.

### Return Value(s)

This function returns a single media item.

## Get Users

### Function

`getUsers($numEntries)`

### Input(s)

**$numEntries**: The number of returned items. If this is set to `0` then all items will be returned.

### Return Value(s)

This function returns an array of users.

## Get User

### Function

`getUser($userID)`

### Input(s)

**$userID**: The ID of a user.

### Return Value(s)

This function returns a single user.