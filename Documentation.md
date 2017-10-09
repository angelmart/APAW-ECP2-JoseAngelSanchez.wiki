# Introducción
Gestión de empresas y personal.
Esta aplicación permitirá crear empresas y personal, obtener la información de los mismos y eliminar empresas.

## Entities
A continuación presentamos el diagrama de clases del paquete de entidades:

![diagramaClases](https://github.com/angelmart/APAW-ECP2-JoseAngelSanchez/blob/master/ECP-company-staff.png)

# API REST
## Crear una nueva empresa POST /companies
Admite varias veces el mismo nombre de empresa, pero no llamadas sin nombre on con nombre vacío. En caso de suministrar varios nombres diferentes se tomará como válido el último introducido.

Ejemplo: POST /companies {company1}

Entrada | Respuesta | Respuesta sin nombre de empresa o nombre vacío
-- | -- | --
companyName:String Nombre de la empresa | CREATED (201) | BAD_REQUEST(400) {"error":"CompanyNameInvalidException"}

## Leer una empresa GET /companies/{id}
Ejemplo: GET /companies/1

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {"id":1,"name":"company1"} | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"NumberFormatException"}


## Lista de las empresas GET /companies
Ejemplo: GET /companies

Parámetros | Respuesta
-- | --
-- | OK (200) [{"id":1,"name":"company1"}, {"id":2,"name":"company2"}]

## Crear una nueva persona (personal) POST /staffs
Admite varias veces el mismo nombre de persona, pero no llamadas sin nombre on con nombre vacío. En caso de suministrar varios nombres diferentes se tomará como válido el último introducido.

Ejemplo: POST /staffs {Federico}


Entrada | Respuesta | Respuesta sin nombre del personal o nombre vacío
-- | -- | --
staffName:String Nombre de la persona | CREATED (201) | BAD_REQUEST(400) {"error":"StaffInvalidException"}

## Leer una persona (personal) GET /staffs/{id}
Ejemplo: GET /staffs/1

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {"name":"Federico"} | BAD_REQUEST(400){"error":"StaffIdNotFoundException"}{"error":"NumberFormatException"}


## Lista de las personas (personal) GET /staffs
Ejemplo: GET /staffs

Parámetros | Respuesta
-- | --
-- | OK (200) [{"name":"Federico"}, {"name":"Diego"}] 

## Eliminar una empresa DELETE /companies/{id}
Responde con OK si se elimina con éxito, error en caso contrario.

Ejemplo: DELETE /companies/1

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"NumberFormatException"}


