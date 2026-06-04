# San Sebastián Turismo - Desarrollo de bloques Gutenberg

Proyecto WordPress desarrollado para la web de turismo y ocio de San Sebastián. La parte más relevante a nivel técnico es la creación de una librería de bloques personalizados para Gutenberg, pensados para que el equipo de contenidos pueda construir páginas complejas sin tocar código.

## Resumen ejecutivo

- Desarrollo de bloques personalizados de WordPress con Gutenberg.
- Editor construido con React mediante las APIs oficiales de `@wordpress/block-editor` y `@wordpress/components`.
- Contrato de datos definido en `block.json`, usado como fuente de configuración, atributos y assets del bloque.
- Compilación con `@wordpress/scripts`, que empaqueta JavaScript, JSX, SCSS y assets para WordPress.
- Renderizado mixto: bloques estáticos guardados en `post_content` y bloques dinámicos renderizados en PHP con `render.php`.
- Integración con WordPress, ACF, Polylang, consultas `WP_Query`, AJAX y estilos responsive.

## Arquitectura y estructura

```txt
SanSebastianTurismo_PRO/
+-- dev/
|   +-- dss-hero/              # Bloque Hero con slider, fondos e iconos CTA
|   +-- dss-att/               # Antetítulo + título + texto
|   +-- dss-grid2cpt/          # Grid dinámico de CPTs con filtros
|   +-- fullwith-ctas/         # Jumbotron full width con CTAs
|   +-- ...                    # Resto de bloques personalizados
+-- wp-content/
    +-- themes/
        +-- themebloques/
            +-- blocks/        # Bloques compilados usados por WordPress
            +-- functions.php  # Registro de bloques y lógica del tema
```

La carpeta `dev/` contiene el código fuente de cada bloque. Tras compilar, los assets resultantes se integran en `wp-content/themes/themebloques/blocks/`, desde donde WordPress los registra y los carga en el editor y en el frontend.

## Contexto funcional

La solución se centra en dar autonomía al equipo editorial de turismo para construir páginas, secciones visuales, grids de contenido y llamadas a la acción desde Gutenberg, manteniendo una base técnica modular y reutilizable.

## Cómo está hecho cada bloque

Cada bloque sigue una estructura parecida:

```txt
dss-att/
+-- src/
|   +-- dss-att/
|       +-- block.json
|       +-- edit.js
|       +-- save.js
|       +-- editor.scss
|       +-- style.scss
+-- package.json
```

El archivo `block.json` define el nombre del bloque, categoría, scripts, estilos y atributos editables. Esta parte funciona como contrato de datos entre el editor React, el guardado del bloque y el renderizado en frontend.

Ejemplo real simplificado de `dss-att`:

```json
{
  "apiVersion": 3,
  "name": "create-block/dss-att",
  "title": "DSS Antetítulo + Título + Texto",
  "attributes": {
    "paragraph1": { "type": "string", "default": "Primer párrafo" },
    "heading": { "type": "string", "default": "Título principal" },
    "paragraph2": { "type": "string", "default": "Segundo párrafo" },
    "showParagraph1": { "type": "boolean", "default": true },
    "showHeading": { "type": "boolean", "default": true },
    "showParagraph2": { "type": "boolean", "default": true },
    "headingLevel": { "type": "string", "default": "h2" }
  },
  "editorScript": "file:./index.js",
  "editorStyle": "file:./index.css",
  "style": "file:./style-index.css"
}
```

## Uso de React en los bloques

React se usa principalmente en la experiencia de edición dentro de Gutenberg. Cada bloque expone una función `Edit` que recibe `attributes` y `setAttributes`. Los atributos representan el estado persistente del bloque y `setAttributes` actualiza ese estado.

Ejemplo del bloque `dss-att`:

```jsx
export default function Edit({ attributes, setAttributes }) {
  const {
    paragraph1,
    heading,
    paragraph2,
    showParagraph1,
    showHeading,
    showParagraph2,
    headingLevel
  } = attributes;

  return (
    <>
      <InspectorControls>
        <PanelBody title={__('Configuración de visibilidad', 'dss-att')}>
          <ToggleControl
            label={__('Mostrar título', 'dss-att')}
            checked={showHeading}
            onChange={(value) => setAttributes({ showHeading: value })}
          />
          <SelectControl
            label={__('Nivel del título', 'dss-att')}
            value={headingLevel}
            options={[
              { label: 'H1', value: 'h1' },
              { label: 'H2', value: 'h2' }
            ]}
            onChange={(value) => setAttributes({ headingLevel: value })}
          />
        </PanelBody>
      </InspectorControls>

      <div {...useBlockProps()}>
        {showHeading && (
          <RichText
            tagName={headingLevel}
            value={heading}
            onChange={(value) => setAttributes({ heading: value })}
            placeholder="Escribe el título..."
          />
        )}
      </div>
    </>
  );
}
```

En este patrón, React no se usa como SPA independiente, sino como capa de interfaz dentro del editor de WordPress. Gutenberg proporciona los componentes (`RichText`, `InspectorControls`, `PanelBody`, `ToggleControl`, `MediaUpload`, etc.) y React organiza el estado, la vista previa y las interacciones.

## Tipado y contrato de atributos

En este repositorio los bloques están escritos principalmente en JavaScript/JSX. El tipado del modelo de datos se define de forma declarativa en `block.json`, indicando si cada atributo es `string`, `boolean`, `array` u `object`.

Este contrato se puede representar fácilmente en TypeScript. Por ejemplo, los atributos del bloque `fullwith-ctas` se podrían modelar así:

```ts
type CtaType = 'basico' | 'descarga' | 'green' | 'externo' | 'shop';

interface CtaItem {
  text: string;
  url: string;
  ctaType: CtaType;
  customSvg?: string;
}

interface FullwithCtasAttributes {
  topElementType: 'preTitle' | 'button';
  preTitle: string;
  buttonUrl: string;
  buttonIcon: 'none' | 'blog' | 'shop';
  title: string;
  description: string;
  backgroundType: 'color' | 'image';
  backgroundColor: string;
  backgroundImage: string;
  ctas: CtaItem[];
  customId: string;
}
```

La ventaja de esta estructura es que los datos del bloque quedan claros desde el diseño: Gutenberg sabe qué guardar, React sabe qué editar y el frontend sabe qué renderizar.

## Bloques estáticos y bloques dinámicos

Hay dos enfoques principales:

### Bloques estáticos

Bloques como `dss-att` guardan el HTML final mediante `save.js`. WordPress serializa el resultado en el contenido de la página.

```jsx
export default function Save({ attributes }) {
  const { paragraph1, heading, paragraph2, showHeading, headingLevel } = attributes;

  return (
    <div {...useBlockProps.save()}>
      {paragraph1 && <RichText.Content tagName="p" value={paragraph1} />}
      {showHeading && (
        <RichText.Content tagName={headingLevel} value={heading} />
      )}
      {paragraph2 && <RichText.Content tagName="p" value={paragraph2} />}
    </div>
  );
}
```

Este enfoque es útil para bloques de contenido editorial: textos, títulos, imágenes, botones o secciones visuales que no dependen de consultas dinámicas.

### Bloques dinámicos

Bloques como `dss-grid2cpt` devuelven `null` en `save()` y delegan el frontend en PHP mediante `render.php`.

```js
save: function () {
  return null;
}
```

En PHP se leen los atributos del bloque y se construye una consulta dinámica:

```php
$numberOfPosts = isset($attributes['numberOfPosts']) ? $attributes['numberOfPosts'] : -1;
$postType = isset($attributes['postType']) ? $attributes['postType'] : 'post';
$sector = isset($attributes['sector']) ? $attributes['sector'] : '';

$args = array(
    'post_type'      => $postType,
    'posts_per_page' => $numberOfPosts,
);

if ($postType === 'establecimientos' && !empty($sector)) {
    $args['meta_query'] = array(
        array(
            'key'     => 'sector',
            'value'   => $sector,
            'compare' => '=',
        ),
    );
}

$query = new WP_Query($args);
```

Este enfoque permite que el bloque muestre contenido siempre actualizado: establecimientos, eventos, posts, filtros por ACF, paginación y resultados dependientes del idioma o de parámetros de URL.

## Ejemplos de bloques destacados

### DSS Hero

Bloque de cabecera configurable con dos modos principales: hero tipo slider y hero con CTAs. Permite seleccionar imágenes o vídeos de fondo desde la librería multimedia de WordPress.

```jsx
const onSelectImage = (media, slideIndex = null) => {
  if (slideIndex !== null) {
    const newSlides = [...slides];
    newSlides[slideIndex] = {
      ...newSlides[slideIndex],
      backgroundImage: {
        url: media.url,
        id: media.id,
        alt: media.alt || ''
      }
    };
    setAttributes({ slides: newSlides });
  }
};
```

Aquí React se usa para mantener colecciones editables de slides, actualizar elementos concretos sin mutar el estado original y reflejar los cambios en la vista previa del editor.

### Fullwidth CTAs

Bloque de sección visual a todo ancho con título, descripción, fondo configurable y una lista de CTAs. Usa controles de color, subida de imagen y edición inline con `RichText`.

```jsx
<div
  className="relative w-full min-h-[500px] bg-cover bg-center"
  style={{
    backgroundColor: backgroundType === 'color' ? backgroundColor : undefined,
    backgroundImage:
      backgroundType === 'image' && backgroundImage
        ? `url(${backgroundImage})`
        : undefined
  }}
>
  <RichText
    tagName="div"
    value={title}
    onChange={(title) => setAttributes({ title })}
    placeholder={__('Añade el título...', 'studio')}
  />
</div>
```

### DSS Grid 2 CPT

Bloque dinámico para listar distintos tipos de contenido, incluidos posts, páginas, eventos y establecimientos. En el editor se configuran columnas, tipo de post, orden, imagen destacada, extracto y filtros específicos.

```jsx
<SelectControl
  label="Tipo de post"
  value={postType}
  options={[
    { label: 'Posts', value: 'post' },
    { label: 'Páginas', value: 'page' },
    { label: 'Eventos', value: 'evento' },
    { label: 'Establecimientos', value: 'establecimientos' }
  ]}
  onChange={handlePostTypeChange}
/>
```

El editor React actúa como panel de configuración, mientras que el frontend usa PHP para hacer consultas reales a WordPress y devolver HTML optimizado.

## Registro de bloques en WordPress

Los bloques compilados se registran desde el tema mediante `register_block_type`, apuntando a cada carpeta dentro de `themebloques/blocks`.

```php
function register_custom_att() {
    register_block_type(get_template_directory() . '/blocks/dss-att');
    register_block_type(get_template_directory() . '/blocks/dss-hero');
    register_block_type(get_template_directory() . '/blocks/fullwith-ctas');
    register_block_type(get_template_directory() . '/blocks/dss-grid2');
    register_block_type(get_template_directory() . '/blocks/dss-forms');
}
add_action('init', 'register_custom_att');
```

Este patrón permite que cada bloque sea modular: WordPress lee su `block.json`, carga sus scripts y estilos, y sabe si debe renderizarlo como contenido estático o dinámico.

## Flujo de desarrollo

Cada bloque tiene su propio `package.json` y se compila con `@wordpress/scripts`:

```json
{
  "scripts": {
    "build": "wp-scripts build",
    "start": "wp-scripts start"
  },
  "devDependencies": {
    "@wordpress/scripts": "^26.19.0"
  }
}
```

Flujo habitual:

```bash
cd dev/dss-hero
npm install
npm run start
npm run build
```

Durante desarrollo, `npm run start` recompila al guardar. Para producción, `npm run build` genera los archivos finales minificados que se copian al tema.

## User stories

### Equipo editorial

- Como editor, quiero construir páginas complejas desde Gutenberg sin tocar código.
- Como editor, quiero configurar títulos, textos, imágenes, vídeos, CTAs y grids desde controles visuales.
- Como editor, quiero reutilizar bloques entre páginas para mantener consistencia.

### Desarrollador

- Como desarrollador, quiero que cada bloque tenga un contrato de atributos claro en `block.json`.
- Como desarrollador, quiero separar la edición React del renderizado frontend cuando el contenido sea dinámico.
- Como desarrollador, quiero compilar cada bloque de forma independiente y registrarlo desde el tema.

## Valor aportado

- Sistema modular de bloques reutilizables para construir páginas sin depender del equipo técnico.
- Mejor experiencia editorial dentro de WordPress gracias a controles visuales y edición inline.
- Separación clara entre configuración del bloque, edición en React y renderizado frontend.
- Bloques dinámicos conectados con contenido real de WordPress, ACF, filtros y taxonomías.
- Arquitectura escalable: cada bloque se desarrolla, compila y mantiene de forma independiente.

## Stack tecnológico

- WordPress 6
- Gutenberg Block Editor
- React / JSX
- JavaScript ESNext
- TypeScript como modelo de tipado aplicable a los contratos de atributos
- `@wordpress/scripts`
- PHP
- SCSS / CSS
- ACF
- Polylang
- AJAX / REST API
