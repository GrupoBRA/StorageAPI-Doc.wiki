Versão 2.0.0

## Upload com promise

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
               "file_id":"{hash}",
               "name":"DOC0025.jpg",
               "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":null,
               "status_code":202,
               "url":null,
               "width":null,
               "height":null,
               "upload_tipo_cod":[
                  0
               ]
            },
            {
               "file_id":"{hash}",
               "name":"DOC0026.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status_code":201,
               "url":"https://s3.amazonaws.com/{hash}.jpg",
               "width":970,
               "height":615,
               "upload_tipo_cod":[
                  0
               ]
            },
            {
               "file_id":"{hash}",
               "name":"DOC0027.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status_code":415,
               "url":null,
               "width":null,
               "height":null,
               "upload_tipo_cod":[
                  0
               ]
            }
         ]
      }
   }
}
``` 

## Consultando a lista de promises de uma pessoa física

### [GET] /v2/pessoa-fisica/{pf_id}/promises/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "StorageAPI":{
         "promises":[
            {
               "send_id":"abcd000",
               "timestamp_start":121212333,
               "timestamp_end":1211212334,
               "send_status_code":200,
               "files":[
                  {
                     "file_id":"{hash}",
                     "name":"DOC0025.jpg",
                     "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
                     "timestamp_start":123123123,
                     "timestamp_end":null,
                     "status_code":201,
                     "url":"https://s3.amazonaws.com/{hash}.jpg",
                     "width":970,
                     "height":615,
                     "upload_tipo_cod":[
                        1
                     ]
                  }
               ]
            },
            {
               "send_id":"abcd123",
               "timestamp_start":121212333,
               "timestamp_end":1211212334,
               "send_status_code":200,
               "files":[
                  {
                     "file_id":"{hash}",
                     "name":"DOC0025.jpg",
                     "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
                     "timestamp_start":123123123,
                     "timestamp_end":null,
                     "status_code":201,
                     "url":"https://s3.amazonaws.com/{hash}.jpg",
                     "width":970,
                     "height":615,
                     "upload_tipo_cod":[
                        1
                     ]
                  },
                  {
                     "file_id":"{hash}",
                     "name":"DOC0026.jpg",
                     "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
                     "timestamp_start":123123123,
                     "timestamp_end":321321321,
                     "status_code":201,
                     "url":"https://s3.amazonaws.com/{hash}.jpg",
                     "width":970,
                     "height":615,
                     "upload_tipo_cod":[
                        1,
                        2
                     ]
                  },
                  {
                     "file_id":"{hash}",
                     "name":"DOC0027.jpg",
                     "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
                     "timestamp_start":123123123,
                     "timestamp_end":321321321,
                     "status_code":415,
                     "url":null,
                     "width":null,
                     "height":null,
                     "upload_tipo_cod":[
                        0
                     ]
                  }
               ]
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
               "file_id":"{hash}",
               "name":"DOC0025.jpg",
               "sha1":"38c34f6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":null,
               "status_code":201,
               "url":"https://s3.amazonaws.com/{hash}.jpg",
               "width":970,
               "height":615,
               "upload_tipo_cod":[
                  1
               ]
            },
            {
               "file_id":"{hash}",
               "name":"DOC0026.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status_code":201,
               "url":"https://s3.amazonaws.com/{hash}.jpg",
               "width":970,
               "height":615,
               "upload_tipo_cod":[
                  1
               ]
            },
            {
               "file_id":"{hash}",
               "name":"DOC0027.jpg",
               "sha1":"asdasd6453ab1cef08d42618438e6380fac3ed13",
               "timestamp_start":123123123,
               "timestamp_end":321321321,
               "status_code":415,
               "url":null,
               "width":null,
               "height":null,
               "upload_tipo_cod":[
                  0
               ]
            }
         ]
      }
   }
}
```

Explicando:

A posição "send_status_code" retorna o status code que identifica se o lote foi aceito para processamento ou não:

* 200, caso o lote todo já tenha sido processado;
* 206, caso algum dos arquivos do lote ainda esteja sendo processado;
* 40*, em caso de erros de requisição do front-end;
* 50*, em caso de erro interno no back-end;

Individualmente, cada arquivo remetido também retorna um status code que identifica se o arquivo foi processado com sucesso, se está aguardando processamento ou se foi recusado pela API.

* 201, em caso de sucesso;
* 202, caso tenha sido aceito para processamento;
* 40*, caso o front-end tenha submetido uma requisição inconsistente;
* 415, caso o formato de arquivo remetido não seja suportado;
* 50*, caso durante o processamento do arquivo, o back-end tenha encontrado uma exceção não tratada;