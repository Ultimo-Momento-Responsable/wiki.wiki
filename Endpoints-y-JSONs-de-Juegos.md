# Games
## Get http://localhost:8080/game<br>
Trae todos los juegos cargados, junto a que parametros son permitidos en cada uno.
**JSON de ejemplo:**<br>
```
[
  {
    "id": 1,
    "name": "Encuentra al Repetido",
    "cognitiveDomain": [
      {
        "id": 1,
        "name": "Procesos Atencionales"
      }
    ],
    "gameParam": [
      {
        "id": 1,
        "param": {
          "id": 1,
          "name": "Cantidad de Figuras",
          "className": "FigureQuantity",
          "type": 0
        },
        "maxValue": 20,
        "minValue": 3,
        "spriteSetContent": [
          
        ]
      },
      {
        "id": 2,
        "param": {
          "id": 2,
          "name": "Tiempo Máximo",
          "className": "MaximumTime",
          "type": 0
        },
        "maxValue": 120,
        "minValue": 15,
        "spriteSetContent": [
          
        ]
      },
      {
        "id": 5,
        "param": {
          "id": 3,
          "name": "Tamaño Variable",
          "className": "VariableSize",
          "type": 1
        },
        "maxValue": null,
        "minValue": null,
        "spriteSetContent": [
          
        ]
      },
      {
        "id": 6,
        "param": {
          "id": 4,
          "name": "Conjunto de figuras",
          "className": "SpriteSet",
          "type": 2
        },
        "maxValue": null,
        "minValue": null,
        "spriteSetContent": [
          {
            "id": 1,
            "name": "Flores"
          },
          {
            "id": 2,
            "name": "Frutas"
          }
        ]
      }
    ],
    "params": [
      {
        "id": 1,
        "name": "Cantidad de Figuras",
        "className": "FigureQuantity",
        "type": 0
      },
      {
        "id": 2,
        "name": "Tiempo Máximo",
        "className": "MaximumTime",
        "type": 0
      },
      {
        "id": 3,
        "name": "Tamaño Variable",
        "className": "VariableSize",
        "type": 1
      },
      {
        "id": 4,
        "name": "Conjunto de figuras",
        "className": "SpriteSet",
        "type": 2
      }
    ]
  },
  {
    "id": 2,
    "name": "Encuentra al Nuevo",
    "cognitiveDomain": [
      {
        "id": 1,
        "name": "Procesos Atencionales"
      },
      {
        "id": 2,
        "name": "Memoria"
      }
    ],
    "gameParam": [
      {
        "id": 3,
        "param": {
          "id": 1,
          "name": "Cantidad de Figuras",
          "className": "FigureQuantity",
          "type": 0
        },
        "maxValue": 20,
        "minValue": 3,
        "spriteSetContent": [
          
        ]
      },
      {
        "id": 4,
        "param": {
          "id": 2,
          "name": "Tiempo Máximo",
          "className": "MaximumTime",
          "type": 0
        },
        "maxValue": 60,
        "minValue": 15,
        "spriteSetContent": [
          
        ]
      }
    ],
    "params": [
      {
        "id": 1,
        "name": "Cantidad de Figuras",
        "className": "FigureQuantity",
        "type": 0
      },
      {
        "id": 2,
        "name": "Tiempo Máximo",
        "className": "MaximumTime",
        "type": 0
      }
    ]
  }
]
```