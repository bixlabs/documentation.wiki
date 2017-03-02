**Modularidad, que herramientas brinda para separar codigo (conceptos)  y reutilizacion de los mismos en diferentes areas**
- El framework tiene un generador de rutas con el blueprint.
- Expone por defecto todos los modelos y servicios de forma global.
- El framework es super configurable solo pasando parametros se apegan mucho a la filosofia "Convention_over_configuration". Por ejemplo si yo digo que el enviroment es "prueba" el framework intentara cargar un archivo de configuracion en /config/env/prueba.js y asi sucesivamente.



**Sanitización de valores y en que etapas suceden**
- Utiliza varias capas para la configuracion siendo la mas que mas se adapta a nuestras necesidades
    el .sailsrc que sustituye al .env
- Por defecto el lugar recomendado es config/local.js
- Es posible tambien hacer uso del middleware de sails para modificar el lifecycle de una peticion http y agregar una funcion custom que transforme la data por ejemplo.


**Presentacion, conceptos o herramientas para transformar la data**
- Este framework esta basado en expressjs por lo tanto maneja las respuestas de igual forma adicionando algunas mas por supuesto
   * res.send()
   * res.json()
   * res.view()
- Viene integrado un sistema de internacionalizacion i18n-node.
- Como motor de vistas por defecto utiliza el EJS, sin embargo soporta una gran cantidad de motores.
    Ellos igual indican que deberias usar el por defecto puesto tiene mayores funcionalidades como el manejo de layouts


**Seguridad, restricción, visibilidad de propiedades**
- Al igual que express sail tiene ya proteccion contra la mayoria de los ataques mas comunes como son:
        ```clickjacking, CRSF, CORS, Content Security Policy, DDos, P3P``` y otros alli.
- Para la restriccion de acceso a usuarios no autorizados se usan las policies que en el lifecycle de una peticion se ejecutan muy temprano mucho anes de que el usuario llegue a consultar informacion sensible. 

**Testing, facilidad para probar los diversos componentes de manera unitaria o en conjunto**
- Para los test por defecto sails utiliza mocha, propone una estructura estandar para hacerlas y tiene unos ejemplos de como desarrollarlas.
- Tambien busque en internet ejemplos y la gente ha realizado varios ejemplos.

**Complejidad, cantidad de conceptos, muchos, pocos, bien estructurados**
- Si tiene bastantes conceptos por aprender, puede deberse a que no soy muy pro en node aun, pero con el manual que se gastan se puede aprender.

**Documentacion, calidad, diversidad (documentacion, referencias api, ejemplos) y comunidad activa/pasiva**
- El manual es super extenso pero de verdad que esta muy bien explicado, todos los problemas que me he encontrado la solucion esta en el manual de cosas que solo ojee y no lei con atencion, de verdad que la documentacion esta buenisima.
- La comunidad ha aportado una cantidad absurda de hooks y generators.
- Su Q&A es directamente en stackoverflow donde las respuestas no son instantaneas pero la mayoria tienen respuestas ya.
- En github tambien son bastante activos la ultima pregunta fue hace un dia y ya tiene respuesta.