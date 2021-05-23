## Lista de Escenarios

| Funcionalidad| Cantidad de escenario| Oráculo| Tipo de Datos| Herramienta|Errores encontrados|
|-------|---------|------|--------|--------|-----|
|Crear página|10|Debe crear una página con el texto largo en el título y contenido generado al azar y verificar que la página fue guardada. Las reglas para generar dicho texto se ven en la siguiente imagen: <img width="885" alt="long text" src="https://user-images.githubusercontent.com/78028512/119246722-197fb400-bb41-11eb-8f32-a8e65a3cd162.PNG">|Apriori|Mockaroo|[Error 2](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/2)|
|Crear página|25|Debe crear una página con el texto que contenga secuencias de caracteres que normalmente causan problemas en un página (lo que en mockaroo definen como NastyText) en el título de las páginas y verificar que la página fue guardada. Las reglas para generar dicho texto se ven en la siguiente imagen: <img width="726" alt="nauthyTitle" src="https://user-images.githubusercontent.com/78028512/119246721-197fb400-bb41-11eb-8ded-f50bf1356e2c.PNG">|Apriori|Mockaroo|[Error 1](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/1)<br/>[Error 5](https://github.com/jmonterovalverdeMISO/MISO40103-Entrega7maSemana/issues/5)|
|Crear página|25|Debe crear una página con el texto que contenga secuencias de caracteres que normalmente causan problemas en un página (lo que en mockaroo definen como NastyText) en el contenido de las páginas y verificar que la página fue guardada. Las reglas para generar dicho texto se ven en la siguiente imagen:<img width="723" alt="NaughtyContent" src="https://user-images.githubusercontent.com/78028512/119246723-1a184a80-bb41-11eb-97b1-ef3ae3455a5d.PNG">|Apriori|Mockaroo|-----|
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