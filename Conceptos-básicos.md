# Conceptos básicos

## Modelo, Vista, Controlador (MVC)
Polka-php utiliza el paradigma mvc, aunque el orden de importancia seria c(m-v/v-m), ya que es el controlador el componente principal de la aplicación, básicamente, éste marco de desarrollo puede funcionar con tan solo un controlador.

### Controlador
Es el encargado principal de ejecutar las acciones del usuario, usualmente el controlador responderá al usuario con una vista, o hará peticiones a la base de datos si éste lo requiera.

### Vista 
Representa la respuesta visual del controlador, usualmente la vista es un documento html el cuál puede ser estático o dinámico. Tenga en cuenta que no siempre se necesita de una vista tipo html, las respuestas tipo json, xml son respondidas por el controlador sin ninguna vista (casos típicos de las transferencia de estado representacional) ya que éstas últimas son salidas texto plano, etc.

### Modelo
Es la capa de representación de la base de datos, ésta es la encargada de gestionar las peticiones/acciones que el controlador realiza. El Modelo debe y responde a las acciones del controlador en sentido estricto (o debería), si bien nada impide que la vista acceda a la base de datos con/por otras técnicas, el modelo debe quedar aislado de la vista, el controlador es o debería ser el único intermediario entre estas últimas (modelo y vista).

***

### URL semánticas

Las url semanticas o amigables es utilizada por Polka-php. Es el medio por la cual el controlador recibe las peticiones del usuario, tenga en cuanta lo siguiente...

`www.ejemplo.com/controlador/acción/argumentos++`

el link se traduciría de la siguiente manera

`www.ejemplo.com/clase/método/argumentos++`

seguirá...