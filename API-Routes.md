## Recipes

### - Get all recipes

Returns all the recipes

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/recipes
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
  {
    "Recipes": [
      {
        "id": 1,
        "user_id": 1,
        "name": "Fried Rice",
        "description": "This easy-to-follow recipe combines tender chicken, fragrant herbs and spices, and colorful veggies into a delicious one-pan meal. Perfectly balanced and packed with flavor, it's sure to become a family favorite.",
        "imgUrl": "img.url",
        "createdAt": "05/27/2021"
      }
    ]
  }
```

### - Get details of a photo by id

Returns the details of a spot specified by its id.

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/photos/:photoId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "id": 1,
  "user_id": 1,
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "img_url": "!!REPLACE WITH S3 BUCKET!!",
  "created_at": "02/02/2023",
  "user": { 
     "id": 1,
     "username": "Henry"
   },
  "comments": [
     {
     "id": 1,
     "comment": "nice pic!"
     }
   ],
  "tags": [
     {     
     "id": 1,
     "tag_name": "splendid"
     }
   ]
}
```

- Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:

```json
{
  "message": "Photo couldn't be found",
  "statusCode": 404
}
```

### - Create a new photo

Creates and returns a new photo image

- Require Authentication: true
- Request

  - Method: POST
  - URL:/api/photos
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "supercoolurlhere.com"
}
```

- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "id": 1,
  "user_id": 1,
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "supercoolurlhere.com"
  "created_at": "02/02/2023"
}
```

- Error Response Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "title": "Photo title must be less than 50 characters",
    "city": "City is required",
    "state": "State is required",
    "country": "Country is required",
    "description": "Description is required"
  }
}
```

### - Update/Edit Photo

Updates and returns an existing photo.

- Require Authentication: true
- Require proper authorization: Spot must belong to the current user
- Request
  - Method: PUT
  - URL: /api/photos/:photoId
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "newurl.com"
}
```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "id": 1,
  "user_id": 1,
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "newurl.com"
  "created_at": "02/02/2023"
}
```

- Error Response Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "title": "Photo title must be less than 50 characters",
    "city": "City is required",
    "state": "State is required",
    "country": "Country is required",
    "description": "Description is required"
  }
}
```

- Error response: Couldn't find a photo with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Photo

Deletes an existing photo.

- Require Authentication: true
- Require proper authorization: Photo must belong to the current user
- Request
  - Method: DELETE
  - URL:/api/photos/:photoId
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:

    - Content-Type: application.json
    - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

---
## Comments

### - Get all Comments of the Current User

Returns all comments of the current user

- Require Authentication: true
- Request
  - Method: GET
  - URL: /api/comments/current
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "What an awesome photo!"
        "created_at": "04/15/2021",
        "User": {
          "id": 1,
          "firstName": "Jane",
          "lastName": "Doe",
        },
        "Photos": {
          "id": 1,
          "user_id": 1,
          "title": "DogsAndCats",
          "description": "nice animals",
          "city": "Los Angeles",
          "state": "California",
          "country": "United States"
          "img_url": "!!REPLACE WITH S3 BUCKET!!",
        },
      }
    ]
  }
  ```

### - Get all Comments by a Photo's id

Returns all comments by photo's id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/photos/:photoId/comments
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "What an awesome photo!"
        "created_at": "04/15/2021",
        "User": {
        "id": 1,
        "firstName": "Jane",
        "lastName": "Doe"
      },
      }
    ]
  }
  ```
Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

### - Create a Comment for a Photo based on the Photo's id

Create and return a new comment for a photo specified by id.

- Require Authentication: true
- Request
  - Method: POST
  - URL: /api/photos/:photoId/comments
  - Body:
  ```json
  {
    "comment": "What an awesome photo!"
  }
  ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "What an awesome photo!"
        "created_at": "04/15/2021"
      }
    ]
  }
  ```
  Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Validation error",
    "statusCode": 400,
    "errors": {
    "comment": "Comment is required"
    }
  }
  ```

  Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```


### - Edit a Comment

Update and return an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request
  - Method: PUT
  - URL: /api/comments/:commentId
  - Body:
  ```json
  {
    "comment": "This photo is super cool."
  }
  ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "This photo is super cool."
        "created_at": "04/15/2021"
      }
    ]
  }
  ```

  Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Validation error",
    "statusCode": 400,
    "errors": {
    "comment": "Comment is required"
    }
  }
  ```

 Error response: Couldn't find a Comment with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Comment couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Comment

Delete an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request
  - Method: DELETE
  - URL: /api/comments/:commentId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```

  Error response: Couldn't find a Comment with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Comment couldn't be found",
    "statusCode": 404
  }
  ```

---

## Albums

### - Get details from album by album id

Returns photos from an album by album Id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/album/:albumId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "album_name": "DogsAndCats"
    "photos": [
      {
        "id": 1,
        "user_id": 1,
        "title": "DogsAndCats",
        "description": "nice animals",
        "city": "Los Angeles",
        "state": "California",
        "country": "United States"
        "img_url": "!!REPLACE WITH S3 BUCKET!!",
        "createdAt": "02/02/2023"
      }
    ]

  }
  ```

* Error response: Couldn't find an Album with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```
  {
    "message": "Album couldn't be found",
    "statusCode": 404
  }
  ```

### - Get all Albums

Returns photos from an album by album Id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/albums
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Albums": [
      {
        "album_name": "DogsAndCats"
        "id": 1
      }
    ]
  }
  ```

### - Create an album

Creates an empty album

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/albums
  - Body:

  ```json
  {
    "album_name": "DogsAndCats"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "album_name": "DogsAndCats"
    "photos": []
  }
  ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Validation Error",
    "statusCode": 400,
    "errors": {
      "name": "Name must be 60 characters or less"
    }
  }
  ```

### - Add photo(s) to album

Add photo to an album by photo id

- Require Authentication: true
- Require proper authorization: Current User must be the owner of album and owner of photos
- Request

  - Method: PUT
  - URL: /api/albums/:albumId
  - Body:

  ```json
  {
    "photoId": 1
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Successfully Added"
  }
  ```

- Error Response

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Couldn't find photo with the specified id"
  }
  ```

- Authentication Error Response
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Forbidden"
  }
  ```

### - Delete an album

Delete an album by id

- Require Authentication: true
- Require proper authorization: Current User must be the owner of album
- Request

  - Method: DELETE
  - URL: /api/albums/:albumId
  - Body: none

  ```json
  {
    "album_name": "DogsAndCats"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Successfully Deleted"
  }
  ```

- Error Response

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Couldn't find album with the specified id"
  }
  ```

- Authentication Error Response
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "Forbidden"
  }
  ```

---

## Tags

### - Get all tags

Returns all the Tags

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/tags
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Tags": [
      {
        "id": 1,
        "tag_name": "Funny",
      },
      {
        "id": 2,
        "tag_name": "Romantic",
      }
    ]
  }
  ```

### - Get all tags attatched to an photo

Returns all the Tags for one photo

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/photos/:photoId/tags
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "PhotoId": 5
    "Tags": [
      {
        "id": 1,
        "tag_name": "Funny",
      },
      {
        "id": 2,
        "tag_name": "Romantic",
      }
    ]
  }

* Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```


### - Get tag by id

Returns the Tag by the associated Tag Id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/tags/:tagId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "tag_name": "Funny",
  }
  ```

* Error response: Coulnd't find a Tag with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag couldn't be found",
    "statusCode": 404
  }
  ```

### - Create a new tag

Creates a new tag

- Require Authentication: True
- Request
  - Method: POST
  - URL: /api/tags
  - Body:
  ```json
  {
    "tag_name": "Stunning",
  }
  ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 3,
    "tag_name": "Stunning",
  }
  ```

* Error response: That tag already exists
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "That Tag already exists",
    "statusCode": 400
  }
  ```
### - Add a tag to a photo

Adds a tag to a photo

- Require Authentication: True
- Require proper authorization: Photo must belong to the current user
- Request
  - Method: POST
  - URL: /api/photos/:photoId/tags/:tagId
  - Body: None

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Tag successfully added",
    "statusCode": 200
  }
  ```


* Error response: Couldn't find a Tag with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: Tag already attached to photo
  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag already attached to photo",
    "statusCode": 500
  }
  ```

* Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

### - Remove a tag from a photo

Remove a tag from a photo

- Require Authentication: True
- Require proper authorization: Photo must belong to the current user
- Request
  - Method: DELETE
  - URL: /api/photos/:photoId/tags/:tagId
  - Body: None

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Tag successfully removed",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a Tag with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag couldn't be found",
    "statusCode": 404
  }
  ```

* Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: Tag exists but is not attached to photo
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag not attatched to photo",
    "statusCode": 400
  }
  ```