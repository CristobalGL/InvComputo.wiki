### Pruebas manuales desde Postman o navegador
1. Una vez ejecutada la app, prueba los endpoints:

GET http://localhost:8080/api/equipos/serie/{numeroDeSerie}

2. Buscar equipo por código de activo:

GET http://localhost:8080/api/equipos/activo/{codigoActivo}

3. Crear un equipo (POST):

POST http://localhost:8080/api/equipos

Content-Type: application/json

{

  "codigoActivo": "PC12345",

  "numeroSerie": "SN987654321",

  "marca": "Dell",

  "modelo": "OptiPlex 3080",

  "ubicacion": "CDMX – Sede Central"

}
### Pruebas unitarias (JUnit)
Para ejecutar las pruebas automáticas solo es necesario ejecutar el siguiente comando en el Bash:

mvn test
