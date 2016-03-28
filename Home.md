
# Arquitectura
La aplicación deberá estar diseñada siguiente un patrón arquitectónico de N-Capas hibridado con el
patrón MVC en la línea de lo visto en las sesión de la laboratorio sobre Diseño Arquitectónico.
# Capa de Presentación
Deberán emplearse los siguientes recursos JSF como mínimo:
• Managed Beans: Emplear face-config.xml.
• Reglas de navegación. Emplear face-config.xml
• Internacionalización (i18n) en dos idiomas de todos los textos posibles.
• Uso del método de validación adecuado en formularios.
• Empleo coherente de plantillas en orden a reducir la duplicidad de código JSF.
• Uso de etiquetas Primefaces siempre que sea posible.
# Capa de Negocio
En la capa de negocio deberá seguirse un diseño basado en interfaces de servicios empleando los
patrones Facade y Factory.
# Persistencia
Es obligatorio el empleo del SGBD Hypersonic y por lo tanto la creación y rellenado de la base de datos
de nuestra aplicación a través del archivo LocalDB.script de la carpeta data del proyecto.
Sí es obligatorio que la aplicación se entregue con algún mecanismo de inicialización (un script SQL)
con cierta cantidad de datos de partida disponibles para el usuario final:
• Varios usuarios registrados. Al menos 3 usuarios:
o Todos los usuarios tendrán como “login” usuario1, usuario2, usuario3, etc.
o Se hará coincidir la contraseña con el “login” en todos los usuarios.
• Cada usuario-i será promotor de al menos 10 viajes (se pueden generar automáticamente con
datos ficticios), con plazas entre 1 y 4.
Se da la posibilidad de emplear JPA para la implementación de esta capa.
En caso de no emplear JPA será obligatorio el empleo del patrón DAO/DTO para el diseño del acceso
de la base de datos así como el uso de consultas SQL empleando jdbc. Así mismo, deberá emplearse un
patrón Factory para desacoplar el patrón DAO de su forma de obtención. Se deberán definir como
transaccionales aquellos conjuntos de operaciones SQL que así lo requieran en orden a mantener la
consistencia en la base de datos (control de concurrencia optimista = uso de commit/rollback).