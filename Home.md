                                             ## ÓRDENES DE SERVICIO

***
   ### MÓDULOS NECESARIOS (Dependencias)

***
En la siguiente lista se mostrarán las diferentes dependencias con las que cuenta el  módulo Órdenes de Servicio.
***
* Módulo de Recursos Humanos
* Módulo de Flotillas
* Módulo de órdenes de reparación
* Módulo de Almacén 
* Módulo de Facturación

***
   ### Archivos del Módulo
* Init.py: Este archivo importa el nombre del archivo principal; nombre.py.
* openerp.py: Este archivo contiene la descripción y las especificaciones del módulo que se mostrarán a la hora de  .
  ser instalado.
* Nombre_modulo.py: Este archivo contiene en control de cada una de las funciones con las que se ha desarrollado el módulo para que este funcione de acuerdo con las especificaciones que el usuario requiera. En él, se agregan cada una de las dependencias que tendrá el módulo, así como las funciones, las cuáles son:

                 * Cálculo de impuestos, dependientes de los módulos de Contabilidad, Ventas, Compras y Almacén.

                 * Cambio de productos y movimientos, dependientes de el módulo de Almacén.

                 * Confirmación de la orden de servicio del mismo módulo.

                 * Cancelación de la orden de servicio del mismo módulo.

                 * Creación de factura electrónica.

                 * Cambio de productos.

                 *Cálculo de cuentas referentes al módulo de Contabilidad. 

* Nobmre_view.xml: En este archivo contiene las vistas del módulo, dichas vistas son:
                * Vista Formulario
                * Vista de árbol (En Lista)
                
### Nota:No se pueden Cambiar los documentos con terminación nombre.py y nombre_view.xml en conjunto con los nombres a los objetos.
### Nota: La carpeta del módulo debe tener el nombre de el mismo módulo y es así como se encontrará en el sistema para poder ser instalado.     
 