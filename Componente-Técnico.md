# Generalidades

**Esta aplicación web, esta construida con:**
* [React Js:](https://react.dev/) Para la construcción de la interfaz de usuario.
* [Firebase:](https://firebase.google.com/?hl=es) Para la autenticación de usuarios.
* [Firestore:](https://firebase.google.com/docs/firestore?hl=es-419) Par el servicio de base de datos en tiempo real.
* [Yup:](https://www.npmjs.com/package/yup) Para validar y verificar los datos ingresados por el usuario en los formularios de la página.
* [React Hook Form:](https://react-hook-form.com/) Para gestionar formularios.
* [Cloudinary:](https://cloudinary.com/) Para almacenar y obtener URLs de archivos multimedia seleccionados por los usuarios.
* [Luxon:](https://moment.github.io/luxon/#/) Para formatear, analizar, manejar y manipular fechas y horas en diferentes formatos y zonas horarias.
* [SASS:](https://sass-lang.com/) Como preprocesador de CSS.
* [React Router Dom:](https://reactrouter.com/en/main) Para el enrutamiento en la aplicación web.
* [React Redux:](https://react-redux.js.org/) Para los estados globales de la aplicación.
* [Git:](https://git-scm.com/) Para el control de versiones.
* [GitHub:](https://github.com/) Para rastrear y administrar diferentes versiones del código fuente, alojar el repositorio del código del proyecto de manera remota y colaborar con otros miembros del equipo.
* [Animate.css](https://animate.style/) [y Framer-motion:](https://www.framer.com/motion/) Para animaciones.
* [Bootstrap,](https://getbootstrap.com/) [react-bootstrap,](https://react-bootstrap.github.io/) [y reactstrap:](https://reactstrap.github.io/?path=/story/home-installation--page) Para utilizar componentes predefinidos y personalizarlos.
* [Lottie-web:](https://www.npmjs.com/package/lottie-web) Para agregar animaciones vectoriales. 
* [rc-slider:](https://www.npmjs.com/package/rc-slider) Para que el usuario pueda seleccionar un valor de un rango específico.
* [React-multi-carousel:](https://www.npmjs.com/package/react-multi-carousel) Para crear y personalizar carruseles. 
* [Sweetalert2:](https://sweetalert2.github.io/) Para las alertas y confirmaciones que se muestran.

# Características

## Inicio de sesión y registro

Los usuarios tienen la opción de iniciar sesión por correo y contraseña (si ya se registraron previamente), Google y Facebook. En caso de que sea primera vez que el usuario inicia sesión, este será redirigido a un formulario donde debe diligenciar su información como correo, celular, nombre, foto de perfil, ciudad y dirección, en caso contrario, será redirigido al home page. El usuario también puede registrarse con un correo y contraseña para luego iniciar sesión con ellos. 

## Productos para comprar 

En la pagina web, se enlista toda la ropa, juguetes y artículos que han publicado los usuarios y que se encuentran en venta y/o donación con algunas características, el usuario puede ver los detalles del producto dando click en la card del mismo. 

## Filtro categorías

El usuario puede filtrar cada una de las categorías (ropa, juguetes y artículos) por subcategoría (camisas, faldas, jeans..ect), por talla en el caso de ropa y edad en el caso de juguetes y artículos, por genero (niño, niña, unisex), por estado que hace referencia a una calificación de 1 a 10 de la condición del producto siendo 10 la condición mas alta, por donación y por ultimo por rango de precio. 

## Ordenar los productos

El usuario puede reorganizar el listado de productos Alfabéticamente, A-Z, Alfabéticamente, Z-A, por precio menor a mayor, por precio mayor a menor, por estado menor a mayor, por estado mayor a menor, por el más antiguo o por el más reciente.

## Búsqueda

El usuario puede buscar por nombre de producto. A medida que escribe en la barra de búsqueda, se le van mostrando los productos cuyos nombres contienen los caracteres ingresados por el usuario. 

## Favoritos

La aplicación permite a los usuarios guardar y eliminar productos en su lista de favoritos. Cada producto se muestra con un ícono de corazón. Si el corazón aparece sin relleno, el producto no está en la lista de favoritos del usuario y si está lleno de color rosa es porque se encuentra en favoritos. Al hacer clic en el ícono, si el producto no está en la lista de favoritos este se añadirá a la misma sino será eliminado del listado. 

## Perfil 

En este apartado se mostrará la información relevante del usuario logueado, como lo es su nombre, correo, numero de celular, ciudad, dirección e imagen de perfil. El usuario tiene la opción de editar esta información cada vez que desee. 

## Publicaciónes 

En este apartado el usuario puede ver enlistado todos los productos que el mismo  ha publicado para vender y/o donar, para cada uno de estos productos puede ver cuantas personas lo han visto y cuantas lo han agregado a su lista de favoritos, también tiene la opción de eliminar el producto. 

## Vender y/o Donar

El usuario puede agregar un producto que desee vender o donar, para esto primero debe elegir la categoría del producto que va a publicar (ropa, juguetes o artículos) y luego le aparecerá un formulario que debe diligenciar con toda la información del producto como nombre, descripción, subcategoría, edad o talla, genero, fotos y seleccionar si desea vender o donar, en caso de querer vender debe diligenciar el precio de venta. Al enviar el formulario el producto aparecerá en su lista de publicaciones y también aparecerá en la pagina para que los demás usuarios puedan adquirirlo. 

## Ver sus compras

Los usuarios pueden ver un historial de todos aquellos productos que han adquirido en calidad de compra y/o donación, cada item de este historial muestra la fecha de compra, foto del producto, estado (entregado o cancelado), nombre del producto y la opción “enviar mensaje”. 

## Comunicarse con el vendedor o donador de un producto que compró 

Cómo se mencionó en el apartado anterior, en el historial de productos que han adquirido en calidad de compra y/o donación, para cada producto se tiene la opción “enviar mensaje”, al dar click en esa opción, el usuario es redirigido a **WhatsApp Web** a un chat con el usuario vendedor y de esta forma tener una comunicación directa con el vendedor del producto. 

## Billetera Virtual

La aplicación cuenta con una moneda virtual llamada **KiddoCoins** y es con esta que se pueden realizar compras en la aplicación, 1.000 pesos colombianos equivalen a 1.000 KiddoCoins. El usuario puede recargar dinero a su billetera a través de una cuenta débido o crédito diligenciado un formulario y así aumentar su saldo de KiddoCoins, o por el contrario, puede retirar kiddoCoins a su cuenta débito o crédito, también diligenciando un formulario. Es en esta billetera donde llegaran el dinero en caso de que el usuario realice una venta, esto se verá reflejado en sus kiddoCoins y en el historial de transacciones. 

## Comprar

Cada card y pagina de especificaciones del producto tiene la opción “Comprar”, al dar click sobre ella el producto será agregado al carrito de compra, una vez termine de darle “comprar” a todos los productos que desea adquirir, el usuario puede ir al carrito de compras y allí realizar la compra, en caso de que los kiddoCoins de su billetera no le sean suficientes para la compra no podrá realizarla y allí mismo le aparecerá la opción de recargar para poder realizar la compra. Una vez realice la compra, esta aparecerá el historial de compras y/o donaciones y desde allí tiene la opción de hablar con el vendedor como se explicó anteriormente. 

## Seguridad al comprar

La aplicación ofrece protección al usuario comprador. Cuando un usuario realiza una compra, los kiddoCoins son retenidos por la página. Después de 5 días hábiles desde la compra, el usuario comprador recibirá una alerta en la página para confirmar si ya recibió el producto. Si el usuario selecciona la opción "sí", los kiddoCoins serán depositados automáticamente en la billetera del usuario vendedor. En caso de que el usuario seleccione la opción "no", los kiddoCoins serán devueltos a la billetera del usuario comprador y se cancelará la venta. El usuario comprador tiene 5 días hábiles para responder desde la aparición de la alerta. Si después de 5 días hábiles el usuario no ha respondido, se asume que la entrega del producto se realizó y los kiddoCoins serán depositados automáticamente en la billetera del usuario vendedor.