## Lista de Escenarios

| Funcionalidad| Cantidad de escenario| Oráculo| Tipo de Datos| Herramienta|Errores encontrados|
|-------|---------|------|--------|--------|-----|
|Crear página|10|Debe crear una página con el texto largo en el título y contenido generado al azar y verificar que la página fue guardada. Las reglas para generar dicho texto se ven en la siguiente imagen:|Apriori|Mockaroo|[Error 2](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/2)|
|Crear página|25|Debe crear una página con el texto que contenga secuencias de caracteres que normalmente causan problemas en un página (lo que en mockaroo definen como NastyText) en el título de las páginas y verificar que la página fue guardada. Las reglas para generar dicho texto se ven en la siguiente imagen:|Apriori|Mockaroo|-----|
|Crear página|25|Debe crear una página con el texto que contenga secuencias de caracteres que normalmente causan problemas en un página (lo que en mockaroo definen como NastyText) en el contenido de las páginas y verificar que la página fue guardada. Las reglas para generar dicho texto se ven en la siguiente imagen:|Apriori|Mockaroo|-----|
|Crear Página|1|Crear una página que el título tenga el mínimo de caracteres permitidos (1) y debe permitir guardarla en modo borrador (draft) |Aleatorio|faker|-----|
|Crear Página|1|Crear una página que el título tenga menos del mínimo de caracteres permitidos (1) y no debe permitir guardarla en modo borrador (draft) |Aleatorio|faker|-----|
|Crear Página|1|Crear una página que el título tenga el máximo en base de datos de caracteres permitidos en el UI (255) y debe permitir guardarla en modo borrador (draft) |Aleatorio|faker|-----|
|Crear Página|1|Crear una página que el título tenga el máximo de caracteres permitidos en el UI más 1 (256) y debe fallar guardarla en modo borrador (draft) |Aleatorio|faker|[Error 2](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/2)|
|Crear Página|1|Crear una página que el título tenga el máximo en base de datos de caracteres permitidos en Base de datos (2000) y debe permitir guardarla en modo borrador (draft) |Aleatorio|faker|-----|
|Crear Página|1|Crear una página que el título tenga el máximo de caracteres permitidos en base de datos más 1 (2001) y debe fallar guardarla en modo borrador (draft) |Aleatorio|faker|[Error 2](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/2)|
|Crear Página|1|Crear una página que el contenido tenga el mínimo de caracteres permitidos (1) y debe permitir guardarla en modo borrador (draft) |Aleatorio|faker|-----|
|Crear Página|1|Crear una página que el contenido tenga menos del mínimo de caracteres permitidos ( o sea vacío) y no debe permitir guardarla en modo borrador (draft) |Aleatorio|faker|[Error 1](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/1)|
|Crear Página|1|Crear una página que el título tenga un número de caracteres grande (10000) y debe permitir guardarla en modo borrador (draft). Este campo no tiene un límite máximo|Aleatorio|faker|-----|
|Crear Página|1|Crear una página con un URL en el contenido y debe permitir guardar la página en modo borrador (draft).|Aleatorio|faker|-----|
|Crear Página|2|Crear una página con un URL de una imagen en el contenido y debe permitir guardar la página en modo borrador (draft).|Aleatorio|faker|-----|

## Total de escenarios por funcionalidad
|Funcionalidad|Datos A-priori|Datos semialeatoreos|Datos Aleatoreos|Total|
|-------|-------|-------|-------|-------|
|Crear Página|60||12|72|