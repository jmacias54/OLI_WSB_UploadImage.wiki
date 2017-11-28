Welcome to the OLI_WSB_UploadImage wiki!



[ uploadImage ]


Request 

form-data - uploadGaleria

imagen : file-upload-image

POST : http://dev-unotv.tmx-internacional.net/OLI_WSB_UploadImage/rest/imageServices/uploadGaleria/


Response : 

```json
{
    "pathGallery": "http://dev-unotv.tmx-internacional.net/pyeong-chang/imagenes_galeria",
    "nameGalleryImage": "35-GaleriaUno.jpg"
}
```




[ uploadImage ]


Request 

form-data - multiformat 

imagen : file-upload-image

POST : http://dev-unotv.tmx-internacional.net/OLI_WSB_UploadImage/rest/imageServices/uploadImage/


Response : 

```json
{
    "pathImages": "http://dev-unotv.tmx-internacional.net/unotv/imagenes/",
    "nameImagePrincipal": "11-Principal.jpg",
    "nameImageSquare": "11-Cuadrada.jpg"
}
```