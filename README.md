# BunnyBoard 🐰

[English version](README.en.md)

Pizarra compartida: te pones un nombre, eliges un animal y dibujas o escribes con los demás.
Al pasar el mouse sobre algo se ve de quién es (en el celular: herramienta mano y tocar).

Es un sitio estático, sin compilación. Sin configurar Firebase funciona en **modo local**:
los dibujos se quedan solo en tu navegador.

## Hacerla compartida (gratis, unos minutos)

1. Entra a https://console.firebase.google.com y crea un proyecto (Analytics no hace falta).
2. **Authentication** → Comenzar → Método de acceso → activa **Anónimo**.
3. **Realtime Database** → Crear base de datos → modo bloqueado.
4. En la pestaña **Reglas** pega todo el contenido de `database.rules.json` y publica.
5. **Configuración del proyecto** → Tus apps → Web (`</>`) → registra la app y copia los valores
   a `config.js`. `databaseURL` tiene que estar; si no aparece, cópiala de la página de Realtime Database.

Los valores de `config.js` pueden ser públicos: lo que protege la pizarra son las reglas.

## Publicarla en GitHub Pages

En este repositorio, activa Settings → Pages → Deploy from a branch → `main` y `/ (root)`.
Quedará en `https://bunnybraixen.github.io/bunnyboard/`.

## Cosas que conviene saber

- Cada persona solo puede mover, editar o borrar lo suyo; lo hacen cumplir las reglas del servidor.
- La identidad vive en el navegador: si alguien borra sus datos o cambia de equipo, ya no podrá editar lo anterior.
- Los nombres no son únicos ni se verifican.
- Para moderar, borra elementos (o todo `items`) desde la consola de Firebase.
- Se muestran los 3000 elementos más recientes.
- El plan gratis de Firebase admite 100 conexiones simultáneas.
