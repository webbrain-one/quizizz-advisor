

# quizizz-advisor

Extensión minimalista para Chrome: muestra las respuestas correctas en quizizz.com.

Quizizz advisor en realidad no resuelve automáticamente tus tareas, sino que te muestra una respuesta antes de que se complete la tarea. Se podría considerar agregar la resolución automática en el futuro si alguien la solicita.

¡Funciona en pruebas cuyo creador no tiene cuenta!
Funciona ÚNICAMENTE en quizzes en vivo, a los que te unes mediante un código o enlace, p. ej. https://quizizz.com/join?gc=679341&source=liveDashboard

[![forthebadge](https://forthebadge.com/images/badges/made-with-typescript.svg)](https://forthebadge.com)

¡Únete a nuestro Discord! https://discord.gg/HPecVXeQrF

<details>
  <summary>Capturas de pantalla</summary>

###### \*haz clic para verlo en tamaño mayor\*

##### Opción única
[<img width="400" src="https://i.imgur.com/mnKAkVl.png" alt="Single choice">](https://i.imgur.com/mnKAkVl.png)

##### Selección múltiple
[<img width="400" src="https://i.imgur.com/Ok5021c.png" alt="Multiple choice">](https://i.imgur.com/Ok5021c.png)

##### Respuesta de entrada de texto
[<img width="400" src="https://i.imgur.com/xkviL2x.png" alt="Text input response">](https://i.imgur.com/xkviL2x.png)

</details>

## Instalación

1. **Ve a la página de Releases** (`luego descarga la versión más reciente (.zip)`).
2. **Descomprime** el archivo ZIP.
3. **Ve a la página de extensiones** (`chrome://extensions o Menú de Chrome -> Más herramientas -> Extensiones`).
4. Habilita el **modo desarrollador** (`esquina superior derecha`).
5. Haz clic en **Cargar sin empaquetar** (`o arrastra la carpeta a cualquier parte de la página`).
6. **Indica la carpeta** que descomprimiste.

## Uso
1. Únete al quiz con el enlace de joinmyquiz.com o mediante el código de juego.
2. En el lobby, deberías ver una superposición con la respuesta:
[<img width="75" src="https://i.imgur.com/svLjTi5.png" alt="Answers overlay">](https://i.imgur.com/svLjTi5.png).

## Realizado con

- [TypeScript](https://www.typescriptlang.org/)
- [Webpack](https://webpack.js.org/)
- [Babel](https://babeljs.io/)

## Requisitos previos para compilar

- [npm](https://www.npmjs.com/) o [yarn](https://yarnpkg.com/lang/en/)

## Compilación de desarrollo

```bash
# Clone repo
git clone https://github.com/Lumm1t/quizizz-advisor.git
cd quizizz-advisor/
yarn # or npm install
yarn build:dev # or npm run build:dev
```

## Compilación para producción

```bash
yarn build # or npm run build
```

## Contribuir

Los pull requests son bienvenidos.

## Licencia

[MIT](https://choosealicense.com/licenses/mit/)

## Motivación

No existía un truco que funcionara.

Además, me sorprende lo mal que estaba hecho (código desordenado, bucles estúpidos)
