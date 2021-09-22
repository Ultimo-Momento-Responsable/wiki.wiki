# Planning
## Post localhost:8080/planning<br>
**JSON de ejemplo:**<br>
```
{
  "patientId": 1,
  "stateId": 1,
  "professionalId": 1,
  "startDate": "09-09-2021",
  "dueDate": "17-09-2021",
  "games": [
    {
      "gameId": 1,
      "maxNumberOfSessions": -1,
      "params": {
        "FigureQuantity": "10",
        "VariableSize": true
      }
    }
  ]
}
```

## Get localhost:8080/planning<br>
**JSON de ejemplo:**<br>
```
{
    "content": [
        {
            "id": 17,
            "professional": {
                "id": 1,
                "firstName": "Jorgelina",
                "lastName": "Cordero"
            },
            "patient": {
                "id": 1,
                "firstName": "Julián",
                "lastName": "Marquez",
                "description": "Algunos le dicen Federico Polo",
                "bornDate": "24-11-1996",
                "city": "Villa María",
                "loginCode": "",
                "logged": true
            },
            "creationDatetime": "09-09-2021 18:34:00",
            "startDate": "09-09-2021",
            "dueDate": "17-09-2021",
            "detail": [
                {
                    "id": 30,
                    "hayUnoRepetidoSession": {
                        "id": 18,
                        "figureQuantity": {
                            "id": 18,
                            "figureQuantity": 10,
                            "spanishName": "Cantidad de Figuras",
                            "name": "figureQuantity",
                            "value": "10"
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
                        "settedParams": [
                            {
                                "id": 18,
                                "figureQuantity": 10,
                                "spanishName": "Cantidad de Figuras",
                                "name": "figureQuantity",
                                "value": "10"
                            }
                        ],
                        "endCondition": {
                            "id": 18,
                            "figureQuantity": 10,
                            "spanishName": "Cantidad de Figuras",
                            "name": "figureQuantity",
                            "value": "10"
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
                        ]
                    },
                    "encuentraAlNuevoSession": null,
                    "maxNumberOfSessions": -1,
                    "numberOfSessions": -1,
                    "gameSession": {
                        "id": 18,
                        "figureQuantity": {
                            "id": 18,
                            "figureQuantity": 10,
                            "spanishName": "Cantidad de Figuras",
                            "name": "figureQuantity",
                            "value": "10"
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
                        "settedParams": [
                            {
                                "id": 18,
                                "figureQuantity": 10,
                                "spanishName": "Cantidad de Figuras",
                                "name": "figureQuantity",
                                "value": "10"
                            }
                        ],
                        "endCondition": {
                            "id": 18,
                            "figureQuantity": 10,
                            "spanishName": "Cantidad de Figuras",
                            "name": "figureQuantity",
                            "value": "10"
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
                        ]
                    }
                }
            ],
            "state": {
                "id": 2,
                "name": "Vigente"
            }
        }
    ],
    "pageable": {
        "sort": {
            "sorted": false,
            "unsorted": true,
            "empty": true
        },
        "pageNumber": 0,
        "pageSize": 20,
        "offset": 0,
        "unpaged": false,
        "paged": true
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 1,
    "first": true,
    "numberOfElements": 1,
    "size": 20,
    "number": 0,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "empty": false
}
```

## Get localhost:8080/planning/planningOverview<br>
**JSON de ejemplo:**<br>
```
{
    "content": [
        {
            "planningId": 17,
            "patientName": "Julián Marquez",
            "professionalName": "Jorgelina Cordero",
            "stateName": "Vigente",
            "startDate": "09-09-2021",
            "dueDate": "17-09-2021"
        }
    ],
    "pageable": "INSTANCE",
    "last": true,
    "totalPages": 1,
    "totalElements": 1,
    "first": true,
    "numberOfElements": 1,
    "size": 1,
    "number": 0,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "empty": false
}
```

## Get localhost:8080/planning/{id}<br>
**JSON de ejemplo:**<br>
```
{
    "patientId": 1,
    "patientFirstName": "Julián",
    "patientLastName": "Marquez",
    "professionalId": 1,
    "professionalFirstName": "Jorgelina",
    "professionalLastName": "Cordero",
    "stateName": "Vigente",
    "startDate": "09-09-2021",
    "dueDate": "17-09-2021",
    "games": null,
    "planningList": [
        {
            "gameSessionId": null,
            "game": "Encuentra al Repetido",
            "numberOfSession": -1,
            "parameters": [
                {
                    "id": 18,
                    "figureQuantity": 10,
                    "spanishName": "Cantidad de Figuras",
                    "name": "figureQuantity",
                    "value": "10"
                }
            ]
        }
    ],
    "stateId": null
}
```

## Get localhost:8080/planning/patient_{id}<br>
**JSON de ejemplo:**<br>
```
[
    {
        "id": 17,
        "professional": {
            "id": 1,
            "firstName": "Jorgelina",
            "lastName": "Cordero"
        },
        "patient": {
            "id": 1,
            "firstName": "Julián",
            "lastName": "Marquez",
            "description": "Algunos le dicen Federico Polo",
            "bornDate": "24-11-1996",
            "city": "Villa María",
            "loginCode": "",
            "logged": true
        },
        "creationDatetime": "09-09-2021 18:34:00",
        "startDate": "09-09-2021",
        "dueDate": "17-09-2021",
        "detail": [
            {
                "id": 30,
                "hayUnoRepetidoSession": {
                    "id": 18,
                    "figureQuantity": {
                        "id": 18,
                        "figureQuantity": 10,
                        "spanishName": "Cantidad de Figuras",
                        "name": "figureQuantity",
                        "value": "10"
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
                    "settedParams": [
                        {
                            "id": 18,
                            "figureQuantity": 10,
                            "spanishName": "Cantidad de Figuras",
                            "name": "figureQuantity",
                            "value": "10"
                        }
                    ],
                    "endCondition": {
                        "id": 18,
                        "figureQuantity": 10,
                        "spanishName": "Cantidad de Figuras",
                        "name": "figureQuantity",
                        "value": "10"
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
                    ]
                },
                "encuentraAlNuevoSession": null,
                "maxNumberOfSessions": -1,
                "numberOfSessions": -1,
                "gameSession": {
                    "id": 18,
                    "figureQuantity": {
                        "id": 18,
                        "figureQuantity": 10,
                        "spanishName": "Cantidad de Figuras",
                        "name": "figureQuantity",
                        "value": "10"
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
                    "settedParams": [
                        {
                            "id": 18,
                            "figureQuantity": 10,
                            "spanishName": "Cantidad de Figuras",
                            "name": "figureQuantity",
                            "value": "10"
                        }
                    ],
                    "endCondition": {
                        "id": 18,
                        "figureQuantity": 10,
                        "spanishName": "Cantidad de Figuras",
                        "name": "figureQuantity",
                        "value": "10"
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
                    ]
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

## Get localhost:8080/planning/mobile_patient_{id}<br>
**JSON de ejemplo:**<br>
```
{
    "planningList": [
        {
            "gameSessionId": 18,
            "game": "Encuentra al Repetido",
            "numberOfSession": -1,
            "parameters": [
                {
                    "id": 18,
                    "figureQuantity": 10,
                    "spanishName": "Cantidad de Figuras",
                    "name": "figureQuantity",
                    "value": "10"
                }
            ]
        }
    ]
}