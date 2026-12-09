```markdown
# Mi primera web con imágenes y listas

Página web sencilla creada con **HTML** y estilos básicos con **CSS**, como parte de mi aprendizaje de programación desde cero.

🔗 **Web publicada:** `https://tu-usuario.github.io/`

## Contenido de la página

- Sección de presentación personal
- Sección con una imagen
- Lista desordenada con aprendizajes sobre el trabajo con IA
- Lista ordenada con los pasos para escribir un buen prompt
- Enlaces a otros proyectos

## Tecnologías utilizadas

- HTML5
- CSS (estilos del título y de los `h2`)

## Estructura del proyecto

```
├── index.html
├── luna_en_la_playa.jpg
└── horizontal.jpg
```

## Cómo verla en tu ordenador

1. Descarga o clona el repositorio.
2. Abre el archivo `index.html` con tu navegador.

## Aprendizajes

Esta página es parte de mi proceso de aprendizaje. Me interesa comprobar siempre lo que la IA genera, como se ve en la imagen de ejemplo.

## Enlaces de interés

- [Mi primera APP con IA](https://tuentrenadorvirtualweb.lovable.app)
- [Mi segunda APP](https://pescaenasturias.lovable.app)

## Autor

**Ángel Díaz Fernández**
📧 angeldiazfernandez235@gmail.com
```

Antes de subirlo, revisa estos puntos:

- **Enlaces:** en tu HTML los enlaces no tienen `https://`, así que el navegador los trata como rutas relativas y no llevan a la web. Corrígelos en `index.html` (`href="https://tuentrenadorvirtualweb.lovable.app"`), y el README ya los tiene bien.
- **Imagen:** en el HTML aparece `luna en la playa.jpg` con espacios. Renómbrala como `luna_en_la_playa.jpg` y actualiza la ruta, para que coincida con la estructura del README.
- **Errores del HTML:** en el código hay algunos fallos que conviene corregir antes de publicar. Por ejemplo, `<meta-charset>` debería ser `<meta charset="UTF-8">`, `<meta name=viewport"...">` tiene una comilla de más y falta, `lan="es"` debería ser `lang="es"`, y `<p style="...font-size:24">` necesita `px` y el `;` final. Tus comillas de apertura (`"Me llamo...`) también sobran en el texto.
- **Tu dirección de correo** aparece en la web. Si no quieres que sea pública, bórrala tanto de la página como del README.
