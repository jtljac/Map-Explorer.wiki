Map explorer allows you to upload find, and edit images, through a REST API. This page will go through each endpoint of the API

# GET /api/images/{id}
URL parameters: 
* id: The ID of the image

Example URL: `/api/images/20`

Expected Result:

    Response: 200 OK
    Body: json object with map details

Errors:

    Response: 400 BAD REQUEST
    Meaning: Bad ID

# GET /api/images
Parameters:
 * search: The string to search [Rules can be found here](https://github.com/jtljac/Map-Explorer/wiki/Search-Rules), Not required
 * order: The order for the results to be in, appropriate values are name, uploader, date, or random, Not required
 * orderdir: The order direction for the results to be in, appropriate values are asc or desc, Not required
 * offset: The offset from the beginning of the results to start from, Not required
 * numperpage: The amount of map infos to return, Not required

Example URL: `/api/images?search=forest%20-river&order=random&orderdir=desc&offset=200&numperpage=50`

Expected Result

    Response: 200 OK
    Body: Json array of objects with reduced map details

# POST /api/images
Expected Content-Type: multipart/form-data 
Expected Content:
 * image: An image
 * name: The name of the person submitting the image
 * author: The author of the image, Not Required
 * squareWidth: The grid width of the image, Not Required
 * squareHeight: The grid height of the image, Not Required
 * tags: Any number of tags that apply to the image

Expected Result

    Response: 200 OK
    Body: The ID of the uploaded image

Errors:

    Response: 400 BAD REQUEST
    Body: 00 - Image already uploaded
    Meaning: Image exists on the server

    Response: 400 BAD REQUEST
    Body: 01 - Bad name format, please clean it up
    Meaning: The image name does not match the required format

    Response: 400 BAD REQUEST
    Body: 02 - Your username is bad and you should feel bad, it should only contain letters, numbers, dashes, and underscores
    Meaning: The uploader username doesn't match the required format

    Response: 400 BAD REQUEST
    Body: 03 - That author name is bad and the author should feel bad, it should only contain letters, numbers, dashes, and underscores
    Meaning: The author name doesn't match the required format

# PUT /api/images/{id}/tags
URL Parameters:
 * id: The ID of the image to change the tags of

Example URL: `/api/images/22/tags`

Expected Content:
 * newTags: A json array of tags to override the image's existing tags

Expected Result:

    Response 200 OK

Errors:
    Response: 400 BAD REQUEST
    Body: Unknown Map ID
    Meaning: Image with ID is not found on server

# PUT /api/images/{id}
URL Parameters:
 * id: The ID of the image to change

Example URL: `/api/image/22`

Expected Content:
 * name: The name of the person submitting the image
 * author: The author of the image, Not Required
 * squareWidth: The grid width of the image, Not Required
 * squareHeight: The grid height of the image, Not Required

Expected Result

    Response: 200 OK

Errors:

    Response: 400 BAD REQUEST
    Body: 00 - Unknown Map ID
    Meaning: Cannot find an image with that ID

    Response: 400 BAD REQUEST
    Body: 01 - Bad Username, it should only contain letters, numbers, dashes, and underscores
    Meaning: The uploader username doesn't match the required format

    Response: 400 BAD REQUEST
    Body: 02 - Bad Author name, it should only contain letters, numbers, dashes, and underscores
    Meaning: The author name doesn't match the required format

# DELETE /api/images/{id}
URL Parameters:
 * id: The ID of the image to delete

Query Parameters:
 * blacklist: Whether to blacklist the image to prevent it being uploaded again
   * Default: false


Example URL: `/api/image/20`

Expected Result

    Response: 200 OK

Errors:

    Response: 400 BAD REQUEST
    Body: 00 - Unknown Image
    Meaning: Image with ID is not found on server