# Planning
## Post localhost:8080/patient<br>
**JSON de ejemplo:**<br>
```
{
  "firstName": "Morlano",
  "lastName": "Morlacio",
  "bornDate": "07-09-2011",
  "city": "Villa María",
  "description": "asd",
  "loginCode": "894792",
  "isLogged": false
}
```

## Put localhost:8080/patient/{id}<br>
**JSON de ejemplo:**<br>
```
{
  "firstName": "Guillermo",
  "lastName": "Marquez",
  "bornDate": "29-09-1995",
  "city": "Villa María",
  "description": "",
  "id": 3,
  "loginCode": null
}
```

## Put localhost:8080/patient/deletePatient/{id}<br>
**JSON de ejemplo:**<br>
```
{}
```

## Get localhost:8080/patient<br>
### Busqueda de página de pacientes, sin importar si están habilitados<br>
**JSON de ejemplo:**<br>
```
{
    "content": [
        {
            "id": 1,
            "firstName": "Julián",
            "lastName": "Marquez",
            "description": null,
            "bornDate": "24-11-1996",
            "city": "Villa María",
            "loginCode": null,
            "enabled": false,
            "logged": false
        }
    ],
    "pageable": {
        "sort": {
            "sorted": false,
            "unsorted": true,
            "empty": true
        },
        "offset": 0,
        "pageSize": 20,
        "pageNumber": 0,
        "unpaged": false,
        "paged": true
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 1,
    "number": 0,
    "size": 20,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "first": true,
    "numberOfElements": 1,
    "empty": false
}
```

## Get localhost:8080/patient/activePatients<br>
### Busqueda de página de pacientes activos, donde enabled = true<br>
**JSON de ejemplo:**<br>
```
{
  "content": [
    {
      "id": 1,
      "firstName": "Julián",
      "lastName": "Marquez",
      "description": null,
      "bornDate": "24-11-1996",
      "city": "Villa María",
      "loginCode": null,
      "enabled": true,
      "logged": false
    },
    {
      "id": 3,
      "firstName": "Patty",
      "lastName": "Roides",
      "description": null,
      "bornDate": "12-10-1970",
      "city": "Villa maria",
      "loginCode": "312394",
      "enabled": true,
      "logged": false
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true,
      "empty": true
    },
    "offset": 0,
    "pageSize": 20,
    "pageNumber": 0,
    "unpaged": false,
    "paged": true
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 2,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true,
    "empty": true
  },
  "first": true,
  "numberOfElements": 2,
  "empty": false
}
```

## Get localhost:8080/patient/listed<br>
### Busqueda de lista de pacientes activos, donde enabled = true<br>
**JSON de ejemplo:**<br>
```
[
    {
        "id": 1,
        "firstName": "Julián",
        "lastName": "Marquez",
        "description": null,
        "bornDate": "24-11-1996",
        "city": "Villa María",
        "loginCode": null,
        "enabled": true,
        "logged": false
    }
]
```

## Get localhost:8080/patient/listedAll<br>
### Busqueda de lista de pacientes, sin importar si estan habilitados<br>
**JSON de ejemplo:**<br>
```
[
    {
        "id": 1,
        "firstName": "Julián",
        "lastName": "Marquez",
        "description": null,
        "bornDate": "24-11-1996",
        "city": "Villa María",
        "loginCode": null,
        "enabled": false,
        "logged": false
    }
]
```

## Get localhost:8080/patient/{id}<br>
**JSON de ejemplo:**<br>
```
{
    "id": 1,
    "firstName": "Julián",
    "lastName": "Marquez",
    "description": null,
    "bornDate": "24-11-1996",
    "city": "Villa María",
    "loginCode": null,
    "enabled": false,
    "logged": false
}
```

## Get localhost:8080/patient/{id}/current-plannings<br>
**JSON de ejemplo:**<br>
```
[
    {
        "id": 1,
        "professional": {
            "id": 1,
            "firstName": "Jorgelina",
            "lastName": "Cordero"
        },
        "patient": {
            "id": 1,
            "firstName": "Julián",
            "lastName": "Marquez",
            "description": null,
            "bornDate": "24-11-1996",
            "city": "Villa María",
            "loginCode": null,
            "enabled": false,
            "logged": false
        },
        "creationDatetime": "10-09-2021 16:03:03",
        "startDate": "10-09-2021",
        "dueDate": "23-09-2021",
        "detail": [
            {
                "id": 1,
                "hayUnoRepetidoSession": {
                    "id": 1,
                    "figureQuantity": {
                        "id": 1,
                        "figureQuantity": 3,
                        "name": "figureQuantity",
                        "value": "3",
                        "spanishName": "Cantidad de Figuras"
                    },
                    "maximumTime": null,
                    "results": [],
                    "game": {
                        "id": 1,
                        "name": "Encuentra al Repetido",
                        "cognitiveDomain": [
                            {
                                "id": 1,
                                "name": "Procesos Atencionales"
                            }
                        ],
                        "param": [
                            {
                                "id": 1,
                                "name": "Cantidad de Figuras",
                                "className": "FigureQuantity",
                                "type": 0,
                                "maxValue": 20,
                                "minValue": 3
                            },
                            {
                                "id": 2,
                                "name": "Tiempo Máximo",
                                "className": "MaximumTime",
                                "type": 0,
                                "maxValue": -1,
                                "minValue": 1
                            }
                        ],
                        "stopConditions": []
                    },
                    "name": "Encuentra al Repetido",
                    "params": [
                        {
                            "id": 1,
                            "name": "Cantidad de Figuras",
                            "className": "FigureQuantity",
                            "type": 0,
                            "maxValue": 20,
                            "minValue": 3
                        },
                        {
                            "id": 2,
                            "name": "Tiempo Máximo",
                            "className": "MaximumTime",
                            "type": 0,
                            "maxValue": -1,
                            "minValue": 1
                        }
                    ],
                    "settedParams": [
                        {
                            "id": 1,
                            "figureQuantity": 3,
                            "name": "figureQuantity",
                            "value": "3",
                            "spanishName": "Cantidad de Figuras"
                        }
                    ],
                    "endCondition": {
                        "id": 1,
                        "figureQuantity": 3,
                        "name": "figureQuantity",
                        "value": "3",
                        "spanishName": "Cantidad de Figuras"
                    }
                },
                "encuentraAlNuevoSession": null,
                "maxNumberOfSessions": -1,
                "numberOfSessions": -1,
                "gameSession": {
                    "id": 1,
                    "figureQuantity": {
                        "id": 1,
                        "figureQuantity": 3,
                        "name": "figureQuantity",
                        "value": "3",
                        "spanishName": "Cantidad de Figuras"
                    },
                    "maximumTime": null,
                    "results": [],
                    "game": {
                        "id": 1,
                        "name": "Encuentra al Repetido",
                        "cognitiveDomain": [
                            {
                                "id": 1,
                                "name": "Procesos Atencionales"
                            }
                        ],
                        "param": [
                            {
                                "id": 1,
                                "name": "Cantidad de Figuras",
                                "className": "FigureQuantity",
                                "type": 0,
                                "maxValue": 20,
                                "minValue": 3
                            },
                            {
                                "id": 2,
                                "name": "Tiempo Máximo",
                                "className": "MaximumTime",
                                "type": 0,
                                "maxValue": -1,
                                "minValue": 1
                            }
                        ],
                        "stopConditions": []
                    },
                    "name": "Encuentra al Repetido",
                    "params": [
                        {
                            "id": 1,
                            "name": "Cantidad de Figuras",
                            "className": "FigureQuantity",
                            "type": 0,
                            "maxValue": 20,
                            "minValue": 3
                        },
                        {
                            "id": 2,
                            "name": "Tiempo Máximo",
                            "className": "MaximumTime",
                            "type": 0,
                            "maxValue": -1,
                            "minValue": 1
                        }
                    ],
                    "settedParams": [
                        {
                            "id": 1,
                            "figureQuantity": 3,
                            "name": "figureQuantity",
                            "value": "3",
                            "spanishName": "Cantidad de Figuras"
                        }
                    ],
                    "endCondition": {
                        "id": 1,
                        "figureQuantity": 3,
                        "name": "figureQuantity",
                        "value": "3",
                        "spanishName": "Cantidad de Figuras"
                    }
                }
            }
        ],
        "state": {
            "id": 2,
            "name": "Vigente"
        }
    }
]
```

## Get localhost:8080/patient/lc{loginCode}<br>
**JSON de ejemplo:**<br>
```
{
    "id": 1,
    "firstName": "Julián",
    "lastName": "Marquez",
    "description": null,
    "bornDate": "24-11-1996",
    "city": "Villa María",
    "loginCode": "274088",
    "enabled": false,
    "logged": false
}
```

## Get localhost:8080/patient/fn/{cadena-a-buscar}
### Filtro de pacientes por nombre o apellido, ignorando casing, verificando si enabled = true<br>
**JSON de ejemplo:**<br>
_[donde {cadena-a-buscar} = "ju"] => [localhost:8080/patient/fn/ju]_
```
{
    "id": 1,
    "firstName": "Julián",
    "lastName": "Marquez",
    "description": null,
    "bornDate": "24-11-1996",
    "city": "Villa María",
    "loginCode": "274088",
    "enabled": false,
    "logged": false
}
```

## Post localhost:8080/patient/comment
### Agrega un comentario al paciente<br>
**JSON de ejemplo:**<br>
```
{ 
    "patientId": 1,
    "comment": "El paciente presenta problemas para reconocer ciertas figuras",
    "professionalFirstName": "Jorgelina",
    "professionalLastName": "Cordero"
}
```

## Post localhost:8080/patient/editComment
### Edita un comentario del paciente<br>
**JSON de ejemplo:**<br>
```
{ 
    "patientId": 1,
    "commentId": 1,
    "comment": "El paciente presenta problemas para memorizar ciertas figuras"
}
```

## Post localhost:8080/patient/deleteComment
### Elimina un comentario del paciente<br>
**JSON de ejemplo:**<br>
```
{ 
    "patientId": 1,
    "commentId": 1
}
```