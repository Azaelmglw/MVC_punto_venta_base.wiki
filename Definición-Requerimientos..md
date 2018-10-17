## Propósito 
El presente documento tiene como propósito definir las especificaciones funcionales para el desarrollo de un sistema de punto de venta que permitirá gestionar distintos procesos laborales de la empresa.

### Validación de Clientes.
* Características.
*Cada cliente nuevo debe ser registrado con su información personal dentro del sistema explicando los beneficios que una cuenta personal puede proporcionarle a largo plazo con la acumulación de puntos de adquisisciones en dicho establecimiento.

*En dado caso de que el cliente no desee proporcionar sus datos personales para su respectivo registro, será almacenada su <<compra>> en un registro que maneje todos los clientes sin registrar <<público en general>>. 

Los clientes que no cuenten con una cuenta personal no tendrán acceso a los respectivos descuentos que la empresa brinda a sus clientes registrados.

* Descripción.
Se manejarán 3 niveles de descuento a los cuáles puede escalar un cliente registrado dependiendo del total acumulativo de capital que haya proporcionado a la empresa.
El primer nivel de bono se obtendrá cuando el cliente registrado obtenga un acumulado entre 200 y 500 pesos.
El segundo nivel seré entra 500 y 3000.
El tercer nivel se obtendrá cuando el acumulativo del cliente supere los 3000 pesos. 

### Validación de Usuarios.
* Características.
Existen 2 tipos de usuarios  ingresar al sistema, administrador y vendedores. Existen diferentes vendedores por sucursal y un administrador global.
Cada una de las sucursales tiene acceso a una cartera de clientes unificada de modo que cada cliente puede obtener sus respectivos beneficios sin importar la sucursal donde realice su compra.
* Descripción.
* Administrador
* Vendedor
 
### Requerimientos Funcionales:
El sistema debe permitir la consulta, administración, registro, modificación y eliminación de los siguientes aspectos de la empresa de manera sencilla y coherente con las siguientes características:

### Productos

-> Un código del producto.

-> Un nombre que identifique al producto.

-> Un tipo que permita definir la categoría a la que pertenece ese producto en específico.

-> El nombre de la marca del producto.

-> La manera en la que se vende el producto, esto puede ser por pieza, litro, kilo, gramo, etc. Dependiendo del producto.

-> El precio de el artículo mencionado según sus especificaciones.

-> La cantidad total y actual de el respectivo producto en almacen.

### Usuarios

-> Un código que identifique al usuario unequívocamente.

-> Nombre

-> Apellido Paterno

-> Apellido Materno

-> Tipo de empleado, puede ser Administrador o Vendedor.

-> Teléfono

-> RFC

-> Calle

-> Colonia

-> Número Exterior.

-> Número Interior.

-> Código Postal.

-> Email.

-> Ciudad.

-> Estado.

-> Número de cuenta bancaria.

-> CURP.

### Proveedores

-> Código que identifique al proveedor.

-> Nombre.

-> Apellido Paterno.

-> Apellido Materno.

-> Empresa ala que este pertenece.

-> Calle.

-> Colonia.

-> Código Postal.

-> Email.

-> Teléfono.

-> Ciudad.

-> Estado.

-> Contraseña requerida para acceder al sistema y a los privilegios destinados a dicho usario dentro de este.

### Ventas.

-> El código de la venta.

-> La fecha en la que se realizó.

-> El Cliente que realizó la compra.

-> El empleado que realizó la venta.

-> Un subtotal que muestre el costo total sin aplicación de IVA.

-> El porcentaje de Impuestos sobre Valor Aplicado.

-> El total agregando tanto el IVA como el subtotal. 

En el aspecto de ventas debe existir un detalle en el que sea desplegado la información complementaria de dicha venta. Esta información manejará los productos que se compraron en dicha venta la cantidad de dichos productos, el precio en el que actualmente se venden y el total acumulado.

### Compras

-> El código de la compra.

-> La fecha de la compra.

-> El empleado que realizó dicha compra.

-> El proveedor al que se le realizó la compra.

-> Un subtotal que muestre el costo total sin aplicación de IVA.

-> El porcentaje de Impuestos sobre Valor Aplicado.

-> El total agregando tanto el IVA como el subtotal.

### Consulta de Información (Ventas).
* Características.
El sistema permite al vendedor realizar un proceso de ventas hacia sus clientes y estos registros serán almacenados para su corte en determinado tiempo.
* Descripción.
El sistema debe almacenar y realizar el proceso de ventas en el cual se registren las características de productos para determinar el Stock de productos —Si se decrementa o cancela la venta—. 

### Consulta de Información (Compras).
* Características.
El sistema permite al vendedor realizar un proceso de compras hacia sus proveedores y estos registros serán almacenados para elevar el Stock de productos o notificar de posibles insuficiencias de productos.
* Descripción.
El sistema debe almacenar y realizar el proceso de compras en el cual se registren las características de productos para determinar el Stock de productos y las fechas en las que son comprados. 

### Modificaciones de Información.
* Características.
El sistema ofrecerá al administrador editar información general acerca de los productos así como su precio y la existencia del mismo, de la misma manera la edición de sus empleados existentes, clientes y proveedores.
* Descripción.
El sistema debe almacenar y validar la información que se edita, posterior debe mostrar alertas en casos de eliminar datos o llenados de administrador extraños.

### Procesos Sencillos.
* Características.
El sistema ofrecerá al usuario procesos laborales claros
* Descripción.
El sistema ofrecerá al usuario la manera de realizar un proceso con interfaces claras y entendibles, así como un rendimiento más eficaz de los procesos.

### Finalización.
* Características.
El sistema debe garantizar la culminación de procesos.
* Descripción.
El sistema permitirá al administrador dar a conocer cuando un proceso ha finalizado, así como cancelaciones o validaciones de información. 