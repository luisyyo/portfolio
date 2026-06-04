# Puerto Sostenible - Headless CMS con Astro y WordPress

## Resumen ejecutivo

Proyecto web para el **III Congreso Puerto Sostenible**, construido con una arquitectura headless: **Astro 6** genera el frontend estatico y **WordPress** actua como CMS desacoplado mediante la REST API. La solucion esta orientada a contenido editorial, rendimiento, escalabilidad de secciones y autonomia del equipo no tecnico para gestionar informacion del congreso.

El proyecto no implementa DDD estricto, pero si aplica una separacion clara de responsabilidades parecida a una arquitectura por dominio: el dominio editorial vive en WordPress mediante Custom Post Types y ACF, el contrato de datos se refleja en tipos TypeScript, las rutas de Astro consumen esos datos en build time y los componentes encapsulan presentacion e interaccion.

## Objetivos del proyecto

- Entregar una web rapida, estatica y optimizada para un evento profesional.
- Separar gestion de contenido y experiencia frontend.
- Permitir que ponentes, agenda, paginas y futuras entidades editoriales puedan modelarse desde WordPress.
- Mantener un entorno reproducible con Docker Compose para desarrollo local.
- Crear una base extensible para futuras rutas dinamicas, integraciones de API y despliegue en plataformas tipo Netlify o Vercel.

## Stack tecnologico

- **Astro 6.3.5** como framework principal de frontend y generacion estatica.
- **TypeScript** para tipar contratos de datos consumidos desde WordPress.
- **WordPress con PHP 8.3** como CMS headless.
- **MariaDB 11** como persistencia del CMS.
- **Advanced Custom Fields** para modelar campos editoriales ricos.
- **WordPress REST API** para exponer contenido al frontend.
- **Docker Compose** para orquestar WordPress, base de datos y Astro.
- **Node 22+** como runtime del frontend.
- **Astro View Transitions** para navegacion fluida entre paginas.
- **@fontsource** para servir fuentes de forma local y reducir dependencias externas.

## Arquitectura general

```text
puerto/
  docker-compose.yml
  frontend/
    src/
      components/
      layouts/
      pages/
      scripts/
      types/
  wordpress/
    wp-content/
      themes/
        puerto-sostenible/
          functions.php
          index.php
          style.css
```

La arquitectura se apoya en tres piezas principales:

- **CMS headless**: WordPress define el modelo editorial, registra CPTs y expone datos por REST.
- **Frontend SSG**: Astro consume la API de WordPress durante build/dev y genera HTML estatico.
- **Contrato tipado**: TypeScript documenta y valida la forma esperada de los datos editoriales.

En desarrollo, Astro consume WordPress usando el hostname interno de Docker `http://wordpress`, evitando acoplar el frontend al `localhost` del host. En produccion, el modelo esta preparado para prerenderizar contenido en build time.

## Arquitectura y estructura por responsabilidades

### `frontend/src/pages`

Define rutas y puntos de entrada de la aplicacion.

- `index.astro`: compone la home del congreso con Hero, Agenda, Destacados y Ponentes.
- `ponentes/[slug].astro`: ruta dinamica generada desde el CPT `ponentes`.
- `posts/[slug].astro`: ruta preparada como ejemplo para posts de WordPress.

### `frontend/src/components`

Componentes visuales e interactivos reutilizables.

- `Header.astro`: navegacion desktop/mobile, selector de idioma y CTA.
- `Hero.astro`: hero visual con imagen optimizada, overlay, CTA y efecto parallax.
- `Agenda.astro`: agenda con tabs, carga progresiva de items y estado visual.
- `Destacados.astro`: tarjetas tematicas animadas para explicar claves del programa.
- `Ponentes.astro`: grid de ponentes consumido desde WordPress.
- `Button.astro`: sistema de boton reutilizable con variantes.

### `frontend/src/types`

Contratos de datos del CMS.

- `ponente.ts`: representa el modelo real usado por las vistas de ponente.
- `ponentes.ts`: helper y tipos genericos para consumo del CPT.
- `wordpress.ts`: base para posts y helpers relacionados con WordPress.

### `wordpress/wp-content/themes/puerto-sostenible`

Tema headless propio. No busca renderizar una web publica desde WordPress, sino convertirlo en backend editorial.

- `functions.php`: registra capacidades del tema, CPTs, CORS, campos REST y ajustes de query.
- `index.php`: redireccion o salida minima para evitar mantener templates publicos.
- `style.css`: metadatos del tema.

## Tema WordPress headless

El tema `puerto-sostenible` concentra la logica backend propia del proyecto.

Responsabilidades principales:

- Registrar el CPT **Ponentes** con `show_in_rest`.
- Exponer el endpoint `/wp-json/wp/v2/ponentes`.
- Habilitar soporte de imagen destacada, HTML5 y title tag.
- Exponer campos ACF dentro de la respuesta REST.
- Anadir `featured_image_url` para evitar fetches adicionales de media desde Astro.
- Ajustar limites de consulta del endpoint de ponentes.
- Configurar CORS para facilitar el consumo desde el frontend desacoplado.

Esta estructura se parece a una capa de dominio editorial: el CPT representa la entidad `Ponente`, ACF define atributos de negocio y la REST API funciona como contrato de lectura hacia el frontend.

## Modelo de dominio editorial

### Entidad principal: Ponente

Campos relevantes consumidos por Astro:

- `nombre`
- `cargo`
- `empresa`
- `imagen`
- `biografia`
- `linkedin`
- `twitter`
- `email`
- `anos_experiencia`
- `proyectos_completados`
- `conferencias`
- `areas_expertise`
- `logros`

El frontend no depende directamente de plantillas WordPress. Consume una representacion JSON del ponente, la tipa en TypeScript y la usa para generar tanto el listado como la pagina de detalle.

## User stories

### Visitante del congreso

- Como visitante, quiero entender rapidamente el proposito del congreso desde la home.
- Como visitante, quiero consultar la agenda por dia y ver horarios, ubicacion y bloques destacados.
- Como visitante, quiero conocer los ponentes y acceder a su detalle profesional.
- Como visitante, quiero navegar desde movil con una experiencia clara y adaptada.
- Como visitante, quiero acceder a llamadas a la accion como inscripcion y programa.

### Editor de contenido

- Como editor, quiero gestionar ponentes desde WordPress sin tocar codigo.
- Como editor, quiero completar campos estructurados como cargo, empresa, redes, biografia y foto.
- Como editor, quiero que los cambios de contenido puedan reflejarse en el frontend tras rebuild.
- Como editor, quiero que el modelo de datos sea ampliable a nuevas secciones como agenda, sedes o patrocinadores.

### Desarrollador

- Como desarrollador, quiero levantar todo el entorno con Docker Compose.
- Como desarrollador, quiero consumir WordPress desde Astro con rutas internas de Docker.
- Como desarrollador, quiero tipar los datos que llegan del CMS para reducir errores.
- Como desarrollador, quiero crear nuevas rutas dinamicas siguiendo el patron de `getStaticPaths`.
- Como desarrollador, quiero mantener scripts de cliente compatibles con View Transitions.

## Decisiones tecnicas destacables

### Generacion estatica

Astro esta configurado con `output: 'static'`. Esto permite servir HTML prerenderizado, mejorar tiempos de carga y reducir complejidad en runtime.

### WordPress como backend desacoplado

WordPress se usa por su valor como CMS, no como motor de renderizado. El frontend queda libre para implementar rendimiento, UI y rutas con Astro.

### Contratos TypeScript para contenido CMS

El modelo `Ponente` documenta la forma esperada de los campos ACF y reduce el acoplamiento implicito entre WordPress y componentes.

### Rutas dinamicas con `getStaticPaths`

La pagina `ponentes/[slug].astro` consulta el endpoint REST, genera rutas por slug y pasa cada ponente como prop. Es un patron extensible a posts, sedes, patrocinadores o agenda.

### View Transitions y reinicializacion de scripts

Los componentes con JavaScript de cliente escuchan `DOMContentLoaded` y `astro:page-load`, lo que evita que la navegacion con View Transitions rompa menus, animaciones o interacciones.

### Optimizacion visual

El proyecto usa `astro:assets` en el Hero, fuentes servidas con `@fontsource`, animaciones progresivas con `IntersectionObserver` y carga visual controlada en componentes interactivos.

## Calidad de ingenieria

Aspectos relevantes para un perfil senior:

- Separacion pragmatica entre CMS, contrato de datos y renderizado.
- Entorno reproducible con servicios aislados en Docker.
- Preparacion para contenido dinamico sin sacrificar performance estatica.
- Uso de tipos para limitar fragilidad en integraciones REST.
- Componentes encapsulados con markup, estilos y scripts locales.
- Consideracion explicita de diferencias entre desarrollo y produccion.
- Documentacion operacional amplia: setup, comandos, integracion WordPress, tema y verificacion.
- Patron preparado para escalar nuevas entidades editoriales.

## Flujo de datos

```text
Editor en WordPress
  -> CPT / ACF
  -> WordPress REST API
  -> fetch desde Astro
  -> tipos TypeScript
  -> paginas y componentes Astro
  -> HTML estatico generado
```

Ejemplo real:

```text
Ponentes en WordPress
  -> /wp-json/wp/v2/ponentes
  -> frontend/src/components/Ponentes.astro
  -> frontend/src/pages/ponentes/[slug].astro
  -> listado y detalle del ponente
```

## Escalabilidad funcional

La base actual permite extender el proyecto con nuevas entidades:

- `agenda`: sesiones, horarios, salas, moderadores y ponentes relacionados.
- `sedes`: localizaciones, mapas, accesos y salas.
- `patrocinadores`: niveles, logos, enlaces y descripciones.
- `temas`: tracks del congreso y bloques editoriales.
- `inscripciones`: integracion con formularios o plataformas externas.

El patron recomendado seria repetir el enfoque ya usado en ponentes: CPT en WordPress, campos ACF, exposicion REST, tipo TypeScript, componente de listado y ruta dinamica si aplica.

## Entorno de desarrollo

Servicios definidos en `docker-compose.yml`:

- `db`: MariaDB 11.
- `wordpress`: WordPress con PHP 8.3 y Apache, expuesto en `localhost:8080`.
- `astro`: Node 22 Alpine, expuesto en `localhost:4321`.

Comandos principales:

```bash
docker compose up -d
docker compose logs -f astro
docker compose exec astro npm run build
docker compose run --rm -p 4321:4321 astro npm run preview -- --host 0.0.0.0 --port 4321
```

## Puntos de mejora identificados

- Externalizar configuracion de API mediante variables de entorno.
- Completar la integracion de posts y futuras rutas dinamicas.
- Sustituir datos mock de agenda por CPT + ACF.
- Anadir validacion runtime de respuestas REST si el proyecto crece.
- Incorporar tests de build, accesibilidad y smoke tests de rutas principales.
- Revisar CORS abierto antes de produccion.
- Automatizar rebuild mediante webhook desde WordPress.

## Valor para un puesto Senior Developer

Este proyecto demuestra capacidad para disenar una solucion pragmatica con tecnologias modernas, integrar sistemas heterogeneos, modelar contenido editorial, documentar decisiones tecnicas y preparar una base mantenible para evolucion funcional.

El valor principal no esta en usar muchas capas, sino en escoger una arquitectura suficientemente simple para el alcance actual y suficientemente clara para crecer: WordPress gestiona contenido, Astro entrega performance y TypeScript mantiene el contrato entre ambos mundos.

## Resumen para CV

Desarrollo de sitio web para evento profesional con arquitectura headless basada en Astro 6 y WordPress. Implementacion de frontend estatico, rutas dinamicas, consumo de WordPress REST API, modelado editorial con CPT y ACF, contratos TypeScript, entorno Docker Compose y optimizacion de rendimiento para una experiencia publica rapida y mantenible.
