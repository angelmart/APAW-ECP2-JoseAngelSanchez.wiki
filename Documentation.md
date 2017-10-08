# Introducción
Gestión de empresas y personal.

## Entities
A continuación presentamos el diagrama de clases del paquete de entidades:

# API REST
## Crear una nueva empresa POST /companies
Ejemplo: POST /companies {company1}

Entrada | Respuesta | Respuesta sin nombre de empresa
-- | -- | --
companyName:String Nombre de la empresa | CREATED (201) | BAD_REQUEST(400) {"error":"CompanyNameInvalidException"}

## Leer una empresa GET /companies/{id}
Ejemplo: GET /companies/1

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {2.51} | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"CompanyInvalidException"}


## Lista de las empresas GET /companies
Ejemplo: GET /companies

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {2.51} | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"CompanyInvalidException"}

## Crear una nueva persona de personal POST /staffs
Ejemplo: POST /staffs {staffName}

Entrada | Respuesta | Respuesta sin nombre de empresa
-- | -- | --
companyName:String Nombre de la persona | CREATED (201) | BAD_REQUEST(400) {"error":"StaffNameInvalidException"}

## Leer una persona de staff GET /staffs/{id}
Ejemplo: GET /staffs/1

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {2.51} | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"StaffInvalidException"}


## Lista de las personas de staff GET /staffs
Ejemplo: GET /staffs

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {2.51} | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"CompanyInvalidException"}

## Eliminar una empresa DELETE /companies/{id}
Ejemplo: DELETE /companies/1

Parámetros | Respuesta | Respuesta si id no existe si id no entero
-- | -- | --
-- | OK (200) {2.51} | BAD_REQUEST(400){"error":"CompanyIdNotFoundException"}{"error":"CompanyInvalidException"}


