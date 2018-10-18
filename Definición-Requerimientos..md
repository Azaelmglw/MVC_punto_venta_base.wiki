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
Existen 2 tipos de usuarios  que pueden ingresar al sistema, administrador y vendedores. Existen diferentes vendedores por sucursal y un administrador global.
Cada una de las sucursales tiene acceso a una cartera de clientes unificada de modo que cada cliente puede obtener sus respectivos beneficios sin importar la sucursal donde realice su compra.
* Descripción.
* Administrador
* Vendedor
 
### Requerimientos Funcionales:
La función que debe implementar el sistema como prioridad máxima es la capacidad de conocer las existencias en almacen de cada sucursal activa, por consiguiente, en caso de que un cliente solicitara un producto y no se tuviera en existencia en la sucursal actual, habría la capacidad de obtenerlo mediante un traslado del producto de una sucursal en la que se encuentre disponible dicho producto.

El sistema debe permitir la consulta, administración, registro, modificación y eliminación de los siguientes aspectos de la empresa de manera sencilla y coherente con las siguientes características:

### Sucursales
Al contar con varias sucursales, se deben registrar de igual manera los datos que identifiquen a éstas, donde cada una contendrá de manera independiente a sus Vendedores, Productos, Usuarios, etc.

-> Código de la Sucursal.

-> Calle.

-> Número.

-> Colonia.

-> Código Postal.

-> Email.

-> Teléfono.

-> Ciudad.

-> Estado.

-> Gerente.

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

-> Contraseña requerida para acceder al sistema y a los privilegios destinados a dicho usario dentro de este.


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

Al igual que en el manejo de ventas, las compras necesitan un detalle que desplegue la información complementaria y descriptiva de la adquisisción realizada, este detalle mostrará la cantidad de productos y subtotal de cada uno.

### Validación
Cada parámetro de el manejo de información debe ser validado asegurando la coherencia y estructura de los datos.


El sistema ofrecerá interfaces de usuario que permitan su uso a personal que no necesariamente cuente con conocimientos computacionales. Por lo que debe ser de fácil aprendizaje, manejar lenguaje natural y guiar al usuario mediante íconos identificables fácilmente.


### Finalización.
* Características.
El sistema debe comprobar el correcto almacenamiento y transferencia de datos a lo largo de su implementación y su uso en cada aspecto que lo requiera.
* Descripción.
El sistema permitirá al administrador dar a conocer cuando un proceso ha finalizado, así como cancelaciones o validaciones de información. 