## Propósito 
El presente documento tiene como propósito definir las especificaciones funcionales para el desarrollo de un sistema de punto de venta que permitirá gestionar distintos procesos laborales de la empresa.

### Validación de Clientes.
* Características.
Los clientes que ingresan a las sucursales se dividen en dos, -publico en general y cliente preferente-
* Descripción.
En cierto tiempo comprando productos, el publico en general puede convertirse en cliente preferente disfrutando de beneficios que ofrece la empresa, para ello se almacena su información personal (contacto, nombre, dirección, etc...).  

### Validación de Usuarios.
* Características.
 Existen 2 tipos de usuarios para ingresar al sistema, administrador y vendedores. Existen diferentes vendedores por sucursal y un administrador global.
* Descripción.
Se puede acceder al sistema solo al personal autorizado y ciertas privilegios menos a los vendedores (Solo pueden acceder a la ventana compras). 

### Consulta de Información (Productos). 
* Características.
El sistema ofrecerá al usuario información general acerca de los productos así como su precio y la existencia, clasificación, descripción, etc.
* Descripción.
Muestra información general de los productos.

### Consulta de Información (Empleados).
* Características.
El sistema ofrecerá al usuario información general acerca de los empleados así como su información personal y de contacto.
* Descripción.
Muestra información general de los empleados.

### Consulta de Información (Proveedores).
* Características.
El sistema ofrecerá al usuario información general acerca de los proveedores así como su información personal, de contacto y nombre de la empresa a la que pertenecen.
* Descripción.
Muestra información general de los proveedores.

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