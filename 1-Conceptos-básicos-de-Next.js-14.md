
# Arquitectura de un proyecto de Next.js

Para crear nuestros proyectos con Next.js podemos iniciar nuestros proyectos con el comando:
```npm
npx create-next-app@latest --ts
```

> El flag de `--ts` no es necesario pero se usa para trabajar con Type Script por lo que es recomnedable.

Luego simplemente sigue las indicaciones para la inicialización del proyecto, la estructura por default de las preguntas es la siguiente:
```npm
✔ What is your project named? …  (nombreDeLaApp)
✔ Would you like to use ESLint? … No / Yes (Quieres añadir reglas de Linting)
✔ Would you like to use Tailwind CSS? … No / Yes (Quieres usar Tailwind CSS para los estilos)
✔ Would you like to use `src/` directory? … No / Yes (Facilita organizar la App)
✔ Would you like to use App Router? (recommended) … No / Yes (Esta es la nueva forma de en rutar con Next.js)
✔ Would you like to customize the default import alias (@/*)? … No / Yes (Puedes configurar alias desde un inicio o hacerlo despues)
✔ What import alias would you like configured? …  (Puedes agregar app/*)
```

***

## Explicación de la estructura por default del Proyecto

1. En la carpeta `.next` encontraremos los archivos que Next utiliza para el despliegue de nuestra página web, como el caché, el directorio server, static, etc. Por otro lado, encontramos la carpeta `public` donde podemos encontrar información estática que es pública en nuestro proyecto, como pueden ser fuentes, archivos de pdf, etc.

2. En la carpeta `src/app` encontramos la estructura principal de nuestro proyecto, gracias a la configuración inicial de Next.js, encontramos un `.ico` que será el icono de nuestra web, un archivo `globals.css` con los estilos globales de nuestra web, un archivo `layout.tsx` que es el contenedor padre de nuestra app (un wrapper), un archivo `page.module.css` con los estilos de nuestra ruta principal, recordemos que cuando trabajamos con Next.js nuestros estilos los manejamos a través de módulos, y un archivo `page.tsx` que contiene la estructura inicial de nuestra página por default.

3. El resto de archivos en nuestra raíz son archivos de configuración, que tienen características particulares cada uno, desde la gestión de dependencias, hasta la configuración propia de nuestro proyecto web.

# Cómo crear rutas en Next.js

En Next.js tenemos dos tipos de rutas, rutas estáticas y rutas dinámicas, donde las estáticas están predefinidas, mientras que las dinámicas varían dependiendo de la ruta que les pasemos.

Anteriormente, podíamos crear rutas con el nombre del archivo y con el nombre de la carpeta, ahora el `FileSystem` implementa las rutas a través de las carpetas, donde cada carpeta tiene dentro un `page.tsx`.

## Rutas estáticas
Por ejemplo, si queremos generar una ruta estática podría ser `store`, para esto generemos dentro de `src/app` un nuevo directorio `store` con su archivo `page.tsx` con:

```tsx
export default function Store() {
    return (
        <h1>My Store</h1>
    );
};
```

## Rutas dinámicas
Ahora, para una ruta dinámica tenemos que crear un directorio con el nombre de la ruta dentro de corchetes, por ejemplo: `[category]` y su respectivo archivo `page.tsx` con:

```tsx
interface CategoryProps {
    params: {
        category: string,
    },
};

export default function Category(props: CategoryProps) {
    let { category } = props.params;

    return (
        <h1>Categoría dinamica: {category}</h1>
    );
};
```

> Como estamos usando TypeScript tenemos que usar una interface para especificar que estamos recibiendo en nuestros parametros.


