# ¿Cómo usar CSS?

## Formas de aplicar CSS a una página web

HTML permite definir la estructura y el contenido de una página web, mientras que CSS se encarga de establecer su apariencia visual.

Existen tres formas de incorporar estilos CSS a un documento HTML:

| Método | Sintaxis | Descripción |
| :--- | :--- | :--- |
| CSS externo | `<link>` | Hoja de estilos independiente. |
| CSS interno | `<style>` | Reglas CSS dentro del documento. |
| CSS en línea | `style=""` | Propiedades aplicadas a un elemento concreto. |

## 1. CSS externo

Mediante la etiqueta `<link>`, situada dentro de `<head>`, podemos asociar un documento HTML con una hoja de estilos.

=== "index.html"

    ```html linenums="1"
    <!DOCTYPE html>
    <html lang="es">
    <head>
        <meta charset="UTF-8">
        <title>Mi página web</title>
        <link rel="stylesheet" href="estilos.css">
    </head>
    <body>
        <h1>Aplicaciones Web</h1>
        <p>Aprendiendo CSS.</p>
    </body>
    </html>
    ```

=== "estilos.css"

    ```css linenums="1"
    body {
        background-color: #f0f0f0;
        font-family: Arial, sans-serif;
    }

    h1 {
        color: navy;
        text-align: center;
    }

    p {
        color: #333333;
        font-size: 18px;
    }
    ```

La estructura de archivos del proyecto sería:

```text
mi-web/
├── index.html
└── estilos.css
```

!!! success "Ventajas"

    - Facilita el mantenimiento.
    - Permite compartir estilos entre páginas.
    - Separa la presentación del contenido.

!!! note "HTML5"

    No es necesario utilizar el atributo `type="text/css"`.

## 2. CSS interno

Las reglas CSS se incorporan mediante una etiqueta `<style>` dentro del propio documento.

```html linenums="1" hl_lines="6-15"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>CSS interno</title>
    <style>
        h1 {
            color: green;
            text-align: center;
        }

        p {
            color: blue;
        }
    </style>
</head>
<body>
    <h1>Aplicaciones Web</h1>
    <p>Ejemplo de CSS interno.</p>
</body>
</html>
```

!!! warning "Limitación"

    Los estilos quedan asociados al documento que los contiene, lo que dificulta su reutilización en otras páginas.

## 3. CSS en línea

El atributo `style` permite aplicar propiedades directamente sobre un elemento HTML.

```html linenums="1"
<h1 style="color: blue;">Aplicaciones Web</h1>

<p style="color: red; font-size: 20px;">
    Aprendiendo CSS.
</p>
```

Las propiedades se separan mediante punto y coma (`;`).

!!! danger "Mala práctica"

    Evita utilizar estilos en línea de forma generalizada, puesto que dificultan el mantenimiento y la reutilización del código.

## 4. Comparativa de los métodos

| Característica | CSS externo | CSS interno | CSS en línea |
| :--- | :---: | :---: | :---: |
| Reutilización entre páginas | Alta | Baja | Baja |
| Facilidad de mantenimiento | Alta | Media | Baja |
| Separación HTML y CSS | Sí | Parcial | No |
| Recomendado para proyectos completos | Sí | No | No |

!!! tip "Recomendación"

    Utiliza hojas de estilos externas como método habitual de trabajo.

## 5. Actividades prácticas

### Actividad 1. CSS externo

Crea dos archivos:

- `index.html`
- `estilos.css`

El documento HTML debe contener un encabezado y un párrafo.

Aplica los siguientes estilos:

- Color de fondo gris claro.
- Encabezado azul y centrado.
- Párrafo de color verde.
- Tamaño de letra del párrafo de 20 píxeles.

??? success "Ver solución"

    === "index.html"

        ```html
        <!DOCTYPE html>
        <html lang="es">
        <head>
            <meta charset="UTF-8">
            <title>Actividad 1</title>
            <link rel="stylesheet" href="estilos.css">
        </head>
        <body>
            <h1>Mi primera página con CSS</h1>
            <p>Aprendiendo a utilizar hojas de estilos.</p>
        </body>
        </html>
        ```

    === "estilos.css"

        ```css
        body {
            background-color: lightgray;
        }

        h1 {
            color: blue;
            text-align: center;
        }

        p {
            color: green;
            font-size: 20px;
        }
        ```

### Actividad 2. CSS interno

Modifica la actividad anterior para incorporar los estilos mediante la etiqueta `<style>`.

### Actividad 3. CSS en línea

Modifica nuevamente la actividad utilizando únicamente el atributo `style` de las etiquetas HTML.

## 6. Recursos adicionales

Puedes utilizar CodePen para experimentar con HTML y CSS directamente desde el navegador.

[Acceder a CodePen](https://codepen.io/pen/){ .md-button }

---

**Fuente de consulta**

Material didáctico elaborado tomando como referencia el artículo [¿Cómo usar CSS? de ManzDev](https://lenguajecss.com/css/introduccion/como-usar-css/).
