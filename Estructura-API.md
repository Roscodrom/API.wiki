## Colecciones MongoDB
### Usuarios
Estructura de la colección:
```json
{
    "nickname": "Usuari1",
    "email": "usuari1@example.com",
    "phone_number": "+34612345678",
    "uuid": "ASDF097A9FSDHLUOIPFADA709870AFD",
    "api_key": "abc123xyz456",
    "avatar": "url_a_imatge",
    "historial_partides": ["id_partida1", "id_partida2"],
    "configuracions": {
      "idioma": "català",
      "notificacions": true
    }
}
```
### Diccionarios
Estructura de la colección:
```json
{
    "paraula": "hola",
    "idioma": "català",
    "cops_utilitzada": 4
}
```
### Partidas
Estructura de la colección:
```json
{
    "tipus": "multijugador",
    "id_partida": 1,
    "usuaris": {
      "Usuari1": "ASDF097A9FSDHLUOIPFADA709870AFD", 
      "Usuari2": "ASDF097A9FSDHLUOIPFADA709870AFZ",
      "Usuari3": "ASDF097A9FSDHLUOIPFADA709870AFP"
    },
    "data_inici": "2024-04-16T16:04:23.123",
    "data_fi": "2024-04-16T16:24:43.123",
    "paraules_puntuades": ["HOLA", "ADEU"],
    "lletres_inici": ["A", "B", "C", "D"],
    "puntuacio_usuaris": {
      "Usuari1": 242, 
      "Usuari2": 323, 
      "Usuari3": 12312
    },
}
```
### Historial de acciones
```json
{
    "id_partida": 1,
    "tipus_accio": "Accio1",
    "uuid_jugador": "ASDF097A9FSDHLUOIPFADA709870AFD",
    "data": "2024-04-16T16:24:43.123",
    "dades_adicionals": {
      "paraula_enviada": "HOLA",
      "puntuacio_obtinguda": 15
    } 
}
```
