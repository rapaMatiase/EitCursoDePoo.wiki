El

## Analisis del enunciado (El negocio)

### Paso 1

Hacemos una primera lectura del enunciado, y determinamos cuales son las entidades y sus datos, que posiblemente mas tarde se conviertan en clases. Recordamos que este primer paso es simplemente una lectura rapida donde se ordena la inforamcion, todavia no armamos el diagrama de clases.

El resultado de la priemra lectura es identificar las siguientes entidades;
* CLINETE : 
  * Numero de cliente
  * Nombre
  * Apellido
  * Lista de telefonos
  * Fax
  * Correo electronico
* PEDIDO : 
  * Numero de pedido
  * Fecha sociada
  * Persona de contacto
* LINEA DE DETALLE : 
  * Cantidad
  * Articulo
* ARTICULO
  * Descripcion
  * Categoria
  * Modelo
* REMITO
  * Lista de lineas de detalle
  * Fecha de entrega
  * Direccion de entrega
  * Nombre y aperllido del receptor
* FACTURA
  * Numero de factura
  * Monto
  * Fecha de cobro
  * Forma de pago
