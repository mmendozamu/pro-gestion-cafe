# Pro Gestión Café

Punto de venta (POS) para cafeterías en Chile. Lleva las mesas, manda comandas a barra y cocina, divide la cuenta, reparte propinas y analiza la carta. Funciona con y sin internet.

[![Pro Gestión Café en funcionamiento](capturas/demo.gif)](https://mmendozamu.github.io/proyectos/pro-gestion-cafe/)

[**Ver el video y la ficha completa**](https://mmendozamu.github.io/proyectos/pro-gestion-cafe/) | [Pedir una demostración por WhatsApp](https://wa.me/56910213406) | [Reservar 30 minutos](https://calendar.app.google/bbJz2wiqFJggZBwE7)

> **Estado: piloto, versión 2.1.** Funciona completo y busca sus primeros negocios de prueba. Las imágenes usan un negocio, clientes y ventas inventados.

## Qué hace

| Área | Detalle |
|---|---|
| **Mesas y mostrador** | Cuenta, tiempo y quién atiende cada mesa. Pedidos para servir o llevar |
| **Preparación** | Comandas separadas para barra y cocina, productos agotados del día y pantalla para llamar a retirar por número |
| **Cobro** | Cuenta dividida por productos o en partes, propina voluntaria y registro de la propina de cada persona |
| **Recetas e insumos** | Cada venta descuenta sus ingredientes. Si sube el café en grano, revisa el precio de todas las tazas |
| **Clientes** | Tarjeta de cliente frecuente con sellos y premio |
| **Reportes** | Venta, ganancia y qué hacer con cada producto de la carta |

## Capturas

![Mesas](capturas/mesas.webp)

| Pedido de una mesa | Barra y cocina |
|---|---|
| ![Pedido de una mesa](capturas/pedido.webp) | ![Barra y cocina](capturas/preparacion.webp) |
| **Pantalla de retiro** | **Análisis de la carta** |
| ![Pantalla de retiro](capturas/retiro.webp) | ![Análisis de la carta](capturas/carta.webp) |

En el celular:

<img src="capturas/celular-mesas.webp" width="240" alt="Pro Gestión Café en el celular, pantalla de mesas"> <img src="capturas/celular-preparacion.webp" width="240" alt="Pro Gestión Café en el celular, pantalla de preparacion"> <img src="capturas/celular-pedido.webp" width="240" alt="Pro Gestión Café en el celular, pantalla de pedido">

## Instalación, datos y respaldo

- **Instalación:** se abre en Chrome o Edge y se instala desde el navegador, en computador, tablet o celular.
- **Datos:** quedan en una base de datos dentro del equipo del negocio. No pasan por un servidor.
- **Respaldo:** archivo cifrado con una clave del dueño, con copia automática a una carpeta en computadores con Chrome o Edge.
- **Excel y Google Sheets:** libro con ventas por día, detalle, productos y clientes.

## Seguridad

Respaldo cifrado (AES-256), PIN por persona con bloqueo tras varios errores, funciones por rol, autorización del administrador para operaciones delicadas, registro de actividad y bloqueo de código ajeno. Para informar una falla, mira [SECURITY.md](SECURITY.md).

## Lo que todavía no hace

- No emite boleta electrónica del SII. Entrega un comprobante interno y tiene preparada la conexión con un proveedor autorizado.
- Trabaja con un equipo por negocio.
- El pago con tarjeta se hace en la máquina del banco y se confirma en el sistema.

## Hecho con

JavaScript, IndexedDB y Service Worker, sin bibliotecas para la interfaz. Es una aplicación web instalable (PWA).

Este repositorio muestra el producto. El código fuente es privado.

También existe [Pro Gestión Almacén](https://mmendozamu.github.io/proyectos/pro-gestion-almacen/), para almacenes, minimarkets y negocios de barrio.

[Ver todos mis proyectos en video](https://mmendozamu.github.io/proyectos/).

## Contacto

Marcelo Mendoza, Región del Biobío, Chile. [WhatsApp](https://wa.me/56910213406) | [Página](https://mmendozamu.github.io/) | [LinkedIn](https://www.linkedin.com/in/mendozamarcelo)

© 2026 Marcelo Mendoza. Todos los derechos reservados.
