**Modularidad, ¿Qué herramientas brinda para separar código?, conceptos  y reutilización de los mismos en diferentes areas**
- El framework tiene un generador de rutas con el blueprint.
- Expone por defecto todos los modelos y servicios de forma global.
- El framework es super configurable sólo pasando parametros, se apegan mucho a la filosofía "Convention_over_configuration". Por ejemplo, si yo digo que el enviroment es "prueba" el framework intentará cargar un archivo de configuracion en `/config/env/prueba.js` y así sucesivamente.



**Sanitización de valores y en que etapas suceden**
- Utiliza varias capas para la configuración siendo la mas que mas se adapta a nuestras necesidades
    el .sailsrc que sustituye al .env
- Por defecto el lugar recomendado es `config/local.js`
- Es posible también hacer uso del middleware de sails para modificar el lifecycle de una petición http y agregar una función custom que transforme la data por ejemplo.


**Presentación, conceptos o herramientas para transformar la data**
- Este framework esta basado en ExpressJs por lo tanto maneja las respuestas de igual forma adicionando algunas más por supuesto:
   * res.send()
   * res.json()
   * res.view()
- Viene integrado un sistema de internacionalización i18n-node.
- Como motor de vistas por defecto utiliza el EJS, sin embargo soporta una gran cantidad de motores.
    Ellos igual indican que deberias usar el por defecto puesto tiene mayores funcionalidades como el manejo de layouts


**Seguridad, restricción, visibilidad de propiedades**
- Al igual que express sail tiene ya protección contra la mayoria de los ataques mas comunes como son:
        ```clickjacking, CRSF, CORS, Content Security Policy, DDos, P3P``` y otros alli.
- Para la restricción de acceso a usuarios no autorizados se usan las policies que en el lifecycle de una petición se ejecutan muy temprano, mucho antes de que el usuario llegue a consultar información sensible. 

**Testing, facilidad para probar los diversos componentes de manera unitaria o en conjunto**
- Para los test por defecto se utiliza mocha, propone una estructura estandar para hacerlas y tiene unos ejemplos de como desarrollarlas.
- También busque en internet ejemplos y la gente ha realizado varios ejemplos.

**Complejidad, cantidad de conceptos, muchos, pocos, bien estructurados**
- Si tiene bastantes conceptos pero el manual está bien detallado y se puede aprender facilmente.

**Documentación, calidad, diversidad (documentación, referencias api, ejemplos) y comunidad activa/pasiva**
- El manual es super extenso pero está muy bien explicado, varios problemas que surgieron, los pude solucionar leyendo con atención el manual, la documentacion esta buenísima.
- La comunidad ha aportado una cantidad absurda de hooks y generators.
- Su Q&A es directamente en stackoverflow donde las respuestas no son instantáneas pero la mayoría ya han sido respondidas.
- En github también son bastante activos, la ultima pregunta fue hace un día y ya tiene respuesta.