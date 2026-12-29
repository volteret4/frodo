# Frodo

Aplicación de escritorio ligera (Tauri + Svelte) que reúne varios servicios web en una sola ventana, con una barra lateral para cambiar de uno a otro.

> Experimental y sin terminar.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/frodo/)

## Instalación

Necesitas Node.js, Rust y las [dependencias de Tauri 2](https://v2.tauri.app/start/prerequisites/).

```bash
git clone https://github.com/volteret4/frodo.git && cd frodo
```

**Ahora mismo no se puede compilar desde un clon:** faltan `package.json` y `src-tauri/tauri.conf.json`, porque `.gitignore` excluye todos los `*.json`. Hay que añadirlos al repo antes de que funcione el arranque habitual de Tauri (`npm install && npm run tauri dev`).

## Uso

Pulsa **+** en la barra lateral para añadir un servicio, elige uno de la lista o escribe su dirección, y púlsalo para abrirlo.
