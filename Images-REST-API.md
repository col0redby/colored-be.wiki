Welcome to the colored-be wiki!

## Images REST API

#### Postman collection: [Colored_Images](https://github.com/col0redby/colored-be/blob/master/postman/Colored-%20Images.postman_collection.json)

#### Image upload
```POST /images/upload``` with ```multipart/form-data``` body type and at least one part containing header from
* Content-Type: image/jpeg
* Content-Type: image/png
* Content-Type: image/bmp
* Content-Type: image/gif
* Content-Type: image/tiff

Possible responses:
* 200 OK
* 415 Unsupported Media Type
* 422 Unprocessable Entity
* 500 Internal server error

Example:
```
curl --location --request POST 'localhost:8070/images/upload' --form \
'file=@/home/nikitakharitonov/Projects/colored/coloria-fe/src/assets/images/med.jpg'
```
Response:
```
Status: 200 OK, body: "https://colored-backend-eu-north-1.s3.eu-north-1.amazonaws.com/nkharitonov/original/med.jpg"
```
#### Image create
```POST /images``` with json body.
#### List uploaded images
```GET /images```
#### Get image by id
```GET images/id```
#### Image update
```PUT /images/id``` with json body.
#### Image delete
```DELETE /images/id```