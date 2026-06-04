# Algeciras Market: marketplace local sobre WordPress y WooCommerce

## Resumen ejecutivo

Algeciras Market es una plataforma e-commerce multi-comercio construida sobre WordPress y WooCommerce. El proyecto adapta un CMS tradicional a un modelo de marketplace local con paneles diferenciados para comercios, ayuntamiento/administracion, clientes y reparto.

El valor tecnico principal esta en la personalizacion profunda de WooCommerce: asociacion de productos a comercios, pedidos multi-vendedor, estados parciales por comercio, gestion de envios, estadisticas, cupones, checkout customizado e integracion de pagos con Stripe Connect para repartir importes entre comercios.

Aunque no sigue DDD de forma estricta, el tema esta organizado alrededor de areas de negocio muy claras. La estructura se parece a una separacion por dominios funcionales: Comercio, Producto, Pedido, Pago, Envio, Cliente, Cupon y Administracion.

## Contexto funcional

La plataforma resuelve el caso de un marketplace municipal donde diferentes comercios pueden vender productos desde un unico escaparate online, mientras una entidad administradora puede supervisar catalogos, pedidos, clientes, cupones, estadisticas y operativa de reparto.

Actores principales:

- Cliente: navega comercios y productos, compra, elige entrega o recogida, consulta sus pedidos.
- Comercio: gestiona datos de tienda, catalogo, cupones, pedidos, pagos y estadisticas propias.
- Ayuntamiento / Administracion: gestiona comercios, productos, clientes, categorias, pedidos, cupones, envios y metricas globales.
- Delivery: visualiza pedidos pendientes de envio, marca entregas y registra comentarios operativos.

## Stack tecnologico

- WordPress como CMS base.
- WooCommerce como motor e-commerce.
- PHP para logica de negocio, plantillas y hooks.
- Advanced Custom Fields Pro para modelado de datos de negocio.
- Stripe PHP SDK y gateway WooCommerce personalizado.
- WPML / capa custom de traducciones para soporte multidioma.
- Bootstrap y Bootstrap Icons para interfaz.
- jQuery para interacciones de frontend y backoffice.
- DataTables para tablas de gestion.
- Chart.js para visualizacion de metricas.
- Plugins de soporte: seguridad, cache, SEO, SMTP, Classic Editor y WooCommerce Multilingual.

## Arquitectura y estructura

```text
wp-content/
  themes/
    algecirasmarket/
      functions.php
      front-page.php
      archive-comercios.php
      single-comercios.php
      dashboard*.php
      ayuntamiento*.php
      delivery.php
      busqueda.php
      productos.php
      woocommerce/
        single-product.php
        taxonomy-product_cat.php
        emails/
        myaccount/
      assets/js/
      theme.json
      style.css
  plugins/
    stripe_cbt/
      stripe_cbt.php
      includes/core/gateway_stripe.php
      includes/stripe/
    idiomas_cbt/
      idiomas_cbt.php
      translations.php
```

## Modelo de dominio funcional

### Comercio

El comercio se modela como Custom Post Type `comercios`. Cada comercio contiene datos gestionados con ACF: administrador, datos publicos, datos de gestion, imagenes, direccion, horarios, redes, estado, Stripe account, vacaciones y relaciones con productos.

Plantillas relevantes:

- `archive-comercios.php`: listado publico de comercios con filtros y busqueda.
- `single-comercios.php`: ficha publica del comercio y catalogo asociado.
- `dashboard.php` y `dashboard-comercio.php`: panel privado del comercio.
- `ayuntamiento-comercios.php`: alta, edicion y administracion de comercios desde el panel municipal.

### Producto

Los productos son productos WooCommerce extendidos con ACF para vincularlos a un comercio y soportar casos especificos como productos por peso, precio por kilo, escalas, limites de pedido, imagenes y opciones de entrega/recogida.

Plantillas relevantes:

- `dashboard-productos.php`: gestion de productos por comercio.
- `ayuntamiento-productos.php`: supervision y gestion global de productos.
- `woocommerce/single-product.php`: ficha de producto personalizada.
- `woocommerce/taxonomy-product_cat.php`: listado por categoria personalizado.

### Pedido

El pedido WooCommerce se amplia para soportar multi-comercio. En la creacion del pedido se captura la relacion entre lineas de producto y comercio, y se guardan estados parciales por comercio mediante campos ACF.

Estados custom:

- `wc-completadoparcial`: pedido con una parte completada por algun comercio.
- `wc-entregado`: pedido entregado.

Esto permite que un pedido compuesto por productos de varios comercios avance de forma granular, sin perder la trazabilidad global del pedido WooCommerce.

### Pago

El plugin `stripe_cbt` implementa un gateway WooCommerce propio basado en Stripe. La logica principal esta en `includes/core/gateway_stripe.php`.

Responsabilidades principales:

- Configuracion de claves live/test desde WooCommerce.
- Captura de pago por tarjeta.
- Creacion de charge en Stripe.
- Marcado del pedido como pagado.
- Reduccion de stock.
- Transferencias a cuentas Stripe de comercios.
- Soporte para ajustes y refunds sobre pagos a comercios.
- Cuenta separada para empresa de envio cuando aplica.

### Envio y reparto

La plantilla `delivery.php` implementa un panel operativo para el rol de reparto. Permite filtrar pedidos, marcar entregas, actualizar estados parciales por comercio y registrar comentarios.

El checkout tambien esta personalizado para incluir preferencias de entrega y persistencia del metodo de envio seleccionado.

### Cupones

Los cupones se gestionan como `shop_coupon` de WooCommerce, pero se relacionan con comercios mediante ACF. Hay paneles especificos para comercio y administracion:

- `dashboard-cupones.php`
- `ayuntamiento-cupones.php`

### Estadisticas

Las metricas se muestran con vistas separadas para comercio y administracion:

- `dashboard-estadisticas.php`
- `ayuntamiento-estadisticas.php`

Se apoyan en consultas WooCommerce, DataTables y Chart.js para mostrar ventas, productos vendidos, compradores, importes y evolucion temporal.

## User stories

### Cliente

- Como cliente, quiero buscar productos y comercios para encontrar rapidamente lo que necesito.
- Como cliente, quiero ver la ficha de un comercio con datos de contacto, horarios, descripcion y productos.
- Como cliente, quiero comprar productos de varios comercios en un unico carrito.
- Como cliente, quiero elegir entrega a domicilio o recogida en tienda.
- Como cliente, quiero indicar preferencias de entrega en checkout.
- Como cliente, quiero consultar mis pedidos y ver informacion de devoluciones.

### Comercio

- Como comercio, quiero editar los datos publicos de mi tienda para mantener mi escaparate actualizado.
- Como comercio, quiero crear, editar, publicar, pausar o eliminar productos sin entrar al wp-admin generico.
- Como comercio, quiero gestionar productos con variantes funcionales como peso, precio por kilo y limites de pedido.
- Como comercio, quiero ver mis pedidos pendientes y cambiar el estado de mi parte del pedido.
- Como comercio, quiero consultar estadisticas de ventas y productos vendidos.
- Como comercio, quiero gestionar cupones asociados a mi tienda.
- Como comercio, quiero configurar mi cuenta Stripe para recibir liquidaciones.

### Ayuntamiento / Administracion

- Como administrador municipal, quiero crear comercios y asociarlos a usuarios gestores.
- Como administrador municipal, quiero supervisar productos, pedidos, clientes y cupones de toda la plataforma.
- Como administrador municipal, quiero consultar metricas globales para evaluar actividad comercial.
- Como administrador municipal, quiero ver pedidos pendientes y detectar bloqueos operativos.
- Como administrador municipal, quiero gestionar estados de comercios y datos de contacto.

### Delivery

- Como repartidor, quiero ver los pedidos pendientes de envio.
- Como repartidor, quiero identificar comercios incluidos en un pedido.
- Como repartidor, quiero marcar entregas completas o por comercio.
- Como repartidor, quiero registrar comentarios de entrega.

## Decisiones tecnicas destacables

- Se usa WordPress como plataforma base para acelerar desarrollo, gestion editorial, usuarios, permisos y ecosistema de plugins.
- WooCommerce se mantiene como fuente principal de verdad para carrito, checkout, productos, pedidos, stock y cupones.
- ACF funciona como capa de modelado de datos de negocio, reduciendo la necesidad de tablas custom.
- El dominio marketplace se expresa mediante relaciones entre productos, comercios, pedidos y cuentas Stripe.
- Los paneles front-office evitan exponer el wp-admin generico a usuarios no tecnicos.
- Los estados de pedido se extienden para representar procesos reales de preparacion y entrega.
- El gateway Stripe propio permite reparto de pagos, ajustes y refunds adaptados al modelo multi-comercio.
- La personalizacion WooCommerce se realiza mediante hooks, overrides de plantilla y funciones auxiliares centralizadas.

## Parecido a DDD, sin ser DDD puro

El proyecto no implementa DDD formal: no hay capas explicitas de Domain, Application, Infrastructure ni agregados aislados en clases PHP. Sin embargo, la solucion si refleja una separacion conceptual por dominios de negocio.

Bounded contexts aproximados:

- Catalogo: productos, categorias, fichas, stock y reglas de venta.
- Comercio: datos de tienda, usuario administrador, escaparate y estado operativo.
- Pedido: checkout, lineas, estados globales y estados parciales por comercio.
- Pago: cobro, transferencia a comercios, ajustes y devoluciones.
- Envio: preferencias, reparto, entrega y comentarios.
- Administracion: supervision global y gestion municipal.
- Internacionalizacion: traducciones y URLs por idioma.

La arquitectura esta mas cerca de un WordPress modular por feature que de un monolito generico de plantillas. Cada archivo grande representa una capacidad funcional concreta del negocio.

## Calidad de ingenieria

- Adaptacion de una plataforma CMS/e-commerce estandar a un marketplace multi-vendedor.
- Integracion compleja con WooCommerce usando hooks, filtros, estados custom y overrides.
- Modelado de relaciones de negocio con CPT, ACF y pedidos WooCommerce.
- Implementacion de un gateway de pago propio con Stripe y reparto de importes.
- Construccion de paneles operativos por rol fuera del wp-admin.
- Gestion de pedidos multi-comercio con estados parciales.
- Integracion de reporting con consultas de pedidos, tablas y graficas.
- Resolucion pragmatica de necesidades reales de negocio sobre una base legacy.
- Capacidad para trabajar dentro de restricciones de WordPress sin reescribir toda la plataforma.

## Puntos de mejora identificados

- Separar progresivamente logica de negocio de plantillas PHP hacia servicios o clases reutilizables.
- Sustituir IDs de paginas hardcodeados por opciones configurables.
- Reforzar seguridad en acciones por `GET` con nonces, validacion de permisos y sanitizacion consistente.
- Revisar el flujo de tarjetas para alinearlo con Stripe Elements / Payment Intents y requisitos SCA/PCI actuales.
- Introducir pruebas automatizadas para calculo de pagos, estados parciales y asignacion de comercios a pedidos.
- Centralizar consultas repetidas a WooCommerce y ACF para mejorar mantenibilidad.
- Documentar campos ACF como contrato de datos del dominio.
- Reducir dependencias cargadas por CDN en todas las paginas y cargarlas solo donde se usen.

## Resumen para CV

Desarrollo y mantenimiento de marketplace local multi-comercio sobre WordPress/WooCommerce. Implementacion de tema custom con paneles por rol, CPT de comercios, gestion avanzada de productos y pedidos multi-vendedor, checkout personalizado, estados de pedido propios, estadisticas, cupones e integracion de pagos con Stripe Connect para liquidaciones por comercio. Arquitectura funcional organizada por areas de negocio, con uso intensivo de hooks WooCommerce, ACF, overrides de plantilla, Bootstrap, jQuery, DataTables y Chart.js.
