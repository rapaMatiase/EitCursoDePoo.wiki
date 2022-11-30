El

# Analisis del enunciado (El negocio)

## Paso 1

Hacemos una primera lectura del enunciado, y determinamos cuales son las entidades y sus datos, que posiblemente mas tarde se conviertan en clases. Recordamos que este primer paso es simplemente una lectura rápida donde se ordena la información, todavía no armamos el diagrama de clases.

El resultado de la primera lectura es identificar las siguiente lista.
* CLINETE
* PEDIDO
* LINEA DE DETALLE 
* ARTICULO
* FACTURA
* REMITO

## Paso 2
Hacemos una segunda lectura para identificar la información asociada a cada una de las entidades y el tipo de estas. Puede ser que a la primera lectura o no te des cuenta que existe varias 
*CLIENTE
  * Numero de cliente : String 
  * Nombre : String 
  * Apellido : String
  * Lista de teléfonos : List<String> (3)
  * Fax : String
  * Correo electrónico : String
* PEDIDO : 
  * Numero de pedido : String
  * Fecha asociada : Datetime
  * Persona de contacto : ? (1)
* LINEA DE DETALLE : 
  * Cantidad : Number
  * Articulo : Articulo
* ARTICULO
  * Descripción : String
  * Categoría : String
  * Modelo : String
* REMITO
  * Lista de líneas de detalle : List<Linea de detalle>
  * Fecha de entrega : Datetiem
  * Direccion de entrega : String
  * Nombre y apellido del receptor : (2)
* FACTURA
  * Numero de factura : String
  * Monto : 
  * Fecha de cobro : Datetime
  * Forma de pago : Enum

No analizaremos todas las decisiones ya que algunas las consideramos extremadamente sencillas de tomar, como por ejemplo que un nombre, apellido o un email es un String. Por lo tanto procedemos con las decisiones no tan sencillas o que valen la pena analizar profundamente, y el orden de análisis tiene un objetivo, por lo que solicitamos respetarlo al leerlo.

### Item 1

¿Cuál es el tipo de una persona de contacto? o tal vez la pregunta correcta es ¿Qué datos se necesita para contactar a una persona?, ya que el enunciado no aclara esta información. Probablemente pensaste en un nombre, apellido y un numero de teléfono, y si es suficiente. Obvio que se puede agregar mas información como horario de contacto, teléfono secundario, email, etc. Por lo tanto, el campo podría ser tal vez un String para guardar esos dos datos, y listo. El problema con esa decisión es que no le estamos comunicando al programador que esos son los datos a guardar en ese campo, y ¿Cómo lo resuelvo?. 

Ahora como aseguramos a futuro, pero ¿Cuando el usuario final este utilizando la solucion software que guarde ahi un numero de teléfono y nombre? Seguro están pensando en poner un condicional if que analice si el contenido tiene el formato, pero nuestro documento (diagrama de clases) donde comunica que esos son los datos del atributo 'contacto'?. La respuesta es en ningun lado, por lo que debemos pensar un poco mas y tomar una desicion. Dado que el enunciado no revela mucha mas informacion, y deseamos ser lo mas declarativos en nuestro diagrama, podemos obtar por dos soluciones; La primera es crear una nueva entidad Contacto de entrega que tenga los atriubtos de nombre y cliente, La segunda opción es considerar que existe otra entidad que ya tiene estos datos como atributos propios, y es el cliente, por lo que puede ser que un contacto de entrega es el cliente. Recordamos que el enunciado dice que 'un pedido no puede ser realizado por dos clientes simultáneamente' entonces es razonable pensar que es la persona de contacto. La realidad es que como el eneunciado es muy acotado, no nos queda mas que decidir nosotros, pero en la vida real abria que hablar con el analista funcional o con el cliente si es posible.      
## Item 2
 ¿Cuál es el tipo de una persona de recepticon? Tenemos la misma dicotomia que en caso anterior con el 'persona de contacto', y al final llegamos a que es del tipo cliente. Ahora, tiene algún sentido pensar lo mismo en este caso?, bueno, podria ser posible que un cliente reciba su propio pedido, pero es razonable que si es para una empresa el responsable de recibirlo sea un empleado, y claramente no tendira ningun sentido que cada empleado de otra empresa deba ser registrado como cliente para ser la persona de recepción. Por lo tanto, lo mas sensato seria crear una nueva entidad que representara a esta persona, independiente de que sea o no un cliente. 
### (3) Item
3. Olvidémonos un minuto de que es una lista de teléfono. ¿De que tipo seria un solo teléfono? Seria un String, y no un numero porque con un teléfono esperamos concadenar códigos de áreas.   
