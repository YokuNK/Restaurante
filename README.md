# Restaurante

Punto de venta para restaurantes en Windows. Gestiona el menú, los pedidos, la cocina, la caja y los reportes desde una PC y las tabletas de tu red local.

**[Descargar Restaurante para Windows x64](https://github.com/YokuNK/Restaurante/releases/latest/download/Instalar-Restaurante.exe)** · [Cómo instalar](#primera-instalación) · [Ver versiones](https://github.com/YokuNK/Restaurante/releases)

![Pedidos con el mapa de mesas, el menú y dos campechanas para la mesa 5](capturas/pedidos.png)

## Del pedido al cobro

Elige una mesa, agrega los platillos y anota las indicaciones para cocina. Cuando el pedido esté listo, el mesero recibe el aviso y puede cobrarlo en caja.

| Cocina | Caja |
| --- | --- |
| [![Tres comandas con tiempos y notas de preparación](capturas/cocina.png)](capturas/cocina.png) | [![Cuenta de $242.43 con $300 recibidos y $57.57 de cambio](capturas/caja.png)](capturas/caja.png) |
| Consulta el tiempo de espera y marca el pedido completo como listo. | Revisa el total con IVA, el cambio y el efectivo esperado en el turno. |

## Menú y ventas

| Catálogo de productos | Reportes |
| --- | --- |
| [![Productos con precios antes y después del IVA](capturas/productos.png)](capturas/productos.png) | [![Ventas por hora y desglose por método de pago en modo oscuro](capturas/ventas.png)](capturas/ventas.png) |
| Busca platillos, ajusta precios y desactiva productos. | Consulta las ventas por día, semana, mes o año y descarga el informe. |

## En tableta y teléfono

En una tableta puedes ver el menú y el pedido lado a lado. En el teléfono, usa la barra inferior para alternar entre ambos.

<p align="center">
  <a href="capturas/pedidos-vertical.png"><img src="capturas/pedidos-vertical.png" width="57%" alt="Menú y pedido de la mesa 5 en una tableta vertical"></a>
  <a href="capturas/movil.png"><img src="capturas/movil.png" width="35.6%" alt="Mapa de mesas y menú con navegación inferior en el teléfono"></a>
</p>

Las capturas muestran datos de ejemplo. Selecciona una imagen para verla en tamaño completo.

## Primera instalación

1. En la PC del local, prepara Windows 10 u 11 de 64 bits (Intel o AMD), [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) con contenedores Linux y conexión a Internet.
2. Abre **Instalar-Restaurante.exe** y sigue los pasos. Elige si usarás solo esta computadora o también tabletas en una red privada de confianza.
3. Guarda las contraseñas del propietario y del administrador en un lugar seguro. Crea el acceso directo **Restaurante POS**.
4. Mantén encendidos la PC y Docker Desktop durante el servicio. Si usas tabletas, sigue las instrucciones del asistente para instalar el certificado público del local y abrir el enlace.

## Si ya usas la versión 0.1.0 o 0.2.0

Termina los pedidos, cierra los turnos y comprueba tu respaldo. Abre el nuevo instalador una vez en la misma PC y con la misma cuenta de Windows. Si te pide dar de alta otro restaurante, detente y revisa que estés usando la cuenta correcta. Si antes elegiste una carpeta compartida y prefieres actualizar por Internet, pulsa **Usar Internet**.

## Actualizaciones

Abre **Restaurante POS** en la PC al comenzar la jornada. El asistente busca versiones por Internet sin pedir una cuenta de GitHub. Si hay actividad pendiente, aplaza la actualización. Las tabletas solo necesitan recargar la página.

Antes de cambiar de versión, el asistente verifica el paquete firmado y prueba las migraciones en una copia de los datos. Si falla la comprobación del nuevo servidor, recupera la versión anterior. Si se corta la corriente, vuelve a abrir el acceso directo con Docker en marcha.

Conserva los volúmenes de Docker y la carpeta `%LOCALAPPDATA%\RestaurantePOS`. Protege los archivos de la subcarpeta `backups` y mantén también respaldos periódicos cifrados en otro dispositivo. No subas copias de la base de datos, contraseñas ni información de clientes a GitHub.

## Archivos de descarga

Para instalar solo necesitas **Instalar-Restaurante.exe**. El ejecutable de Windows se distribuye sin firma Authenticode. Puedes verificar su suma SHA-256 con el archivo **SHA256SUMS.txt** de la misma versión.

El asistente utiliza **Restaurante.update** y **Restaurante-images.tar** para actualizarse. También puedes guardar esos dos archivos en una carpeta local o compartida y seleccionarla desde el asistente.
