## EndPoint General
| Recurso | /pokedex                              |
| ------- | ------------------------------------- |
| Body    | {<br>    "id_nombre_pokemon":"1"<br>} |
| Método  | GET                                   |

### Respuestas del servicio:
| Codigo | Cuerpo                                                                                       | Descripcion                         |
| ------ | -------------------------------------------------------------------------------------------- | ----------------------------------- |
| 500    | "mensaje": "Servicio no disponible"                                                          | El WS no se encuentra disponible    |
| 404    | "mensaje":"Pokemon no existe"                                                                | El pokemon no existe                |
| 400    | "mensaje": "Se requiere el nombre del pokemon (id_nombre_pokemon) en el body de la petición" | El body no envia el campo requerido |
| 200    | Diccionario con los datos del pokemon                                                        | Pokemon Existe.                     |


## EndPoint Especifico
| Recurso | /pokedex/filter                             |
| ------- | ------------------------------------------- |
| Body    | {<br>    "id_nombre_pokemon":"pikachu"<br>} |
| Método  | GET                                         |

### Respuestas del servicio:

| Codigo | Cuerpo                                                                                       | Descripcion                         |
| ------ | -------------------------------------------------------------------------------------------- | ----------------------------------- |
| 500    | "mensaje": "Servicio no disponible"                                                          | El WS no se encuentra disponible    |
| 404    | "mensaje":"Pokemon no existe"                                                                | El pokemon no existe                |
| 400    | "mensaje": "Se requiere el nombre del pokemon (id_nombre_pokemon) en el body de la petición" | El body no envia el campo requerido |
| 200    | {<br>"abilities":[+],<br>"idPokeDex":[+],<br>"sprites":[+],<br>"types":[+]<br>}              | Pokemon Existe.                     |