Versão 2.0.0

### [POST] /v2/pessoa-fisica/{pf_id}/

**Input**

* {pf_id}
* name
* mime-type
* sha1
* upload_tipo_cod
* id
* data

Payload:

```Javascript
{
   "files":[
      {
         "name":"DOC0025.jpg",
         "mime-type":"image/jpeg",
         "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
         "upload_tipo_cod":11,
         "id":"ddf80ed94f74ff96810f4f8f3e0de6",
         "data":"/9j/4R1IRXhpZgAATU0AKgAAAAgADAEAAAMAAAABA80AAAEBAAMAAAABAmcAAAECAAMAAAADAAAAngEGAA..."
      }
   ],
   "device":{
      "id":"4782b0e77c00b724",
      "log":{
         "ip":"192.168.234.104",
         "lat":"-7.983676666666666",
         "lon":"-34.83896666666667"
      }
   }
}
```

Retorno:

O endpoint retornará uma "promise" para o upload enviado, conforme exemplo abaixo:

```Javascript
{
   "success":true,
   "data":{
      "StorageAPI":{
         "send_id":"abcd123",
         "timestamp_start":121212333,
         "timestamp_end":null,
         "send_status_code":206,
         "files":[
            {
               "file_id":"abcd123",
               "name":"DOC0025.jpg",
               "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":null,
               "status":202,
               "url":null
            },
            {
               "file_id":"abcd555",
               "name":"DOC0026.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status":201,
               "url":"https://s3.amazonaws.com/abcd555.jpg"
            },
            {
               "file_id":"abcd577",
               "name":"DOC0027.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status":415,
               "url":null
            }
         ]
      }
   }
}
``` 

## Consultando o status de uma promise

### [GET] /v2/pessoa-fisica/{pf_id}/{send_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "StorageAPI":{
         "send_id":"abcd123",
         "timestamp_start":121212333,
         "timestamp_end":1211212334,
         "send_status_code":200,
         "files":[
            {
               "file_id":"abcd123",
               "name":"DOC0025.jpg",
               "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":null,
               "status":201,
               "url":"https://s3.amazonaws.com/abcd123.jpg"
            },
            {
               "file_id":"abcd555",
               "name":"DOC0026.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status":201,
               "url":"https://s3.amazonaws.com/abcd555.jpg"
            },
            {
               "file_id":"abcd577",
               "name":"DOC0027.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status":415,
               "url":null
            }
         ]
      }
   }
}
```