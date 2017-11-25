Welcome to the OLI_WSB_UploadImage wiki!


[ uploadImage ]


Request 

form-data - multiformat 

imagen : file-upload-image

POST : http://localhost:8080/OLI_WSB_UploadImage/rest/imageServices/uploadImage/ 


Response : 

```json
{
    "pathImages": "http://dev-unotv.tmx-internacional.net/unotv/imagenes/",
    "nameImagePrincipal": "9-Principal.jpg",
    "nameImageSquare": "9-Cuadrada.jpg"
}
```