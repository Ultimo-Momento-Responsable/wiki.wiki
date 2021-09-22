# Results
## Post localhost:8080/results/encuentra-al-nuevo<br>
**JSON de ejemplo:**<br>
```
{
    "completeDatetime": "31-08-2021 18:39:40", 
    "canceled": true, 
    "mistakes": 16, 
    "successes": 8, 
    "timeBetweenSuccesses": [0.90767,1.496464,2.078019,1.496943,3.632059,4.448195,5.433872,2.042088], 
    "totalTime": 23.841111, 
    "game": "Encuentra al Nuevo", 
    "encuentraAlNuevoSessionId": 6
}
```

## Post localhost:8080/results/encuentra-al-repetido<br>
**JSON de ejemplo:**<br>
```
{
    "completeDatetime": "30-08-2021 19:44:00",
    "canceled": false,
    "mistakes": 3,
    "successes": 5,
    "timeBetweenSuccesses": [3.5,4,3,8.5,9],
    "totalTime": 30.3,
    "game": "Encuentra al Repetido",
    "hayUnoRepetidoSessionId": 1
}
```

## Get localhost:8080/results/encuentra-al-repetido/{id}<br>
**JSON de ejemplo:**<br>
```
{
    "completeDatetime": "09-09-2021 15:51:29",
    "canceled": false,
    "mistakes": 1,
    "successes": 8,
    "timeBetweenSuccesses": [
        0.5992515,
        0.602087,
        0.7263377,
        1.186122,
        0.5775909,
        1.622215,
        2.079574,
        1.292276
    ],
    "totalTime": 8.68545,
    "game": "Encuentra al Repetido",
    "hayUnoRepetidoSessionId": null,
    "id": 13,
    "patient": "Julián Marquez",
    "params": [
        {
            "id": 14,
            "figureQuantity": 10,
            "spanishName": "Cantidad de Figuras",
            "name": "figureQuantity",
            "value": "10"
        }
    ]
}
```

## Get localhost:8080/results<br>
**JSON de ejemplo:**<br>
```
{
    "content": [
        {
            "id": 13,
            "completeDatetime": "09-09-2021 15:51:29",
            "canceled": false,
            "mistakes": 1,
            "successes": 8,
            "timeBetweenSuccesses": [
                0.5992515,
                0.602087,
                0.7263377,
                1.186122,
                0.5775909,
                1.622215,
                2.079574,
                1.292276
            ],
            "totalTime": 8.68545,
            "patient": "Julián Marquez",
            "game": "Encuentra al Repetido"
        },
        {
            "id": 14,
            "completeDatetime": "09-09-2021 15:51:39",
            "canceled": false,
            "mistakes": 0,
            "successes": 8,
            "timeBetweenSuccesses": [
                0.6640968,
                0.6181488,
                0.7178555,
                1.230113,
                1.524548,
                1.011438,
                0.9506054,
                0.7637329
            ],
            "totalTime": 7.48054,
            "patient": "Julián Marquez",
            "game": "Encuentra al Repetido"
        },
        {
            "id": 13,
            "completeDatetime": "09-09-2021 15:32:16",
            "canceled": false,
            "mistakes": 0,
            "successes": 6,
            "timeBetweenSuccesses": [
                1.574163,
                2.318865,
                2.317245,
                1.880966,
                1.059105,
                1.81258
            ],
            "totalTime": 10.96292,
            "patient": "Julián Marquez",
            "game": "Encuentra al Nuevo"
        },
        {
            "id": 14,
            "completeDatetime": "09-09-2021 15:32:43",
            "canceled": false,
            "mistakes": 6,
            "successes": 6,
            "timeBetweenSuccesses": [
                2.907505,
                1.23251,
                1.638107,
                6.574371,
                7.967304,
                1.375496
            ],
            "totalTime": 21.69529,
            "patient": "Julián Marquez",
            "game": "Encuentra al Nuevo"
        },
        {
            "id": 15,
            "completeDatetime": "09-09-2021 15:52:49",
            "canceled": false,
            "mistakes": 13,
            "successes": 6,
            "timeBetweenSuccesses": [
                0.7835913,
                1.082604,
                2.481064,
                1.166134,
                5.876216,
                3.744549
            ],
            "totalTime": 15.13416,
            "patient": "Julián Marquez",
            "game": "Encuentra al Nuevo"
        }
    ],
    "pageable": "INSTANCE",
    "last": true,
    "totalPages": 1,
    "totalElements": 5,
    "first": true,
    "numberOfElements": 5,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "empty": false
}
```

## Get localhost:8080/results/by-patient/{id}<br>
**JSON de ejemplo:**<br>
```
{
    "hayUnoRepetido": {
        "results": [
            {
                "id": 13,
                "completeDatetime": "09-09-2021 15:51:29",
                "canceled": false,
                "mistakes": 1,
                "successes": 8,
                "timeBetweenSuccesses": [
                    0.5992515,
                    0.602087,
                    0.7263377,
                    1.186122,
                    0.5775909,
                    1.622215,
                    2.079574,
                    1.292276
                ],
                "totalTime": 8.68545
            },
            {
                "id": 14,
                "completeDatetime": "09-09-2021 15:51:39",
                "canceled": false,
                "mistakes": 0,
                "successes": 8,
                "timeBetweenSuccesses": [
                    0.6640968,
                    0.6181488,
                    0.7178555,
                    1.230113,
                    1.524548,
                    1.011438,
                    0.9506054,
                    0.7637329
                ],
                "totalTime": 7.48054
            }
        ]
    },
    "encuentraAlNuevo": {}
}
```

## Get localhost:8080/results/encuentra-al-nuevo/{id}<br>
**JSON de ejemplo:**<br>
```
{
    "completeDatetime": "13-09-2021 17:39:50",
    "canceled": true,
    "mistakes": 1,
    "successes": 1,
    "timeBetweenSuccesses": [
        2.224113
    ],
    "totalTime": 3.72883,
    "game": "Encuentra al Nuevo",
    "encuentraAlNuevoSessionId": null,
    "id": 1,
    "patient": "Julián Marquez",
    "params": [
        {
            "id": 2,
            "figureQuantity": 5,
            "name": "figureQuantity",
            "value": "5",
            "spanishName": "Cantidad de Figuras"
        }
    ]
}
```