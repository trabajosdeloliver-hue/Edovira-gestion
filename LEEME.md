# Inventario Fácil

App de inventario para celular, pensada para usarse sin complicaciones.
La base de datos es una **Google Sheet**: lo que cambies en la hoja aparece en la app, y lo que cambies en la app aparece en la hoja.

```
 Celular (app web / PWA)  ⇄  Google Apps Script  ⇄  Google Sheet
   (GitHub Pages)              (Code.gs, gratis,       Articulos
                                 no se duerme)          Movimientos
```

## Archivos

| Archivo | Va en |
|---|---|
| `Code.gs` | Apps Script (dentro de la hoja de Google) |
| `index.html`, `manifest.json`, `sw.js`, `icon-*.png` | GitHub Pages |

---

## 1. Crear la hoja y el servidor (10 min)

1. Crea una **Google Sheet** nueva. Ponle de nombre, por ejemplo, *Inventario*.
2. Menú **Extensiones → Apps Script**.
3. Borra lo que trae, pega todo `Code.gs` y **cambia la clave** en la línea `const CLAVE = '1234';`. Guarda con 💾.
4. Arriba, elige la función **`configurar`** y presiona **Ejecutar**.
   - Google pedirá permisos: *Revisar permisos → tu cuenta → Configuración avanzada → Ir a (proyecto) → Permitir*.
     El aviso de "app no verificada" es normal: la app es tuya.
   - Esto crea las hojas `Articulos` y `Movimientos`.
5. **Implementar → Nueva implementación → ⚙ → Aplicación web**
   - *Ejecutar como:* **Yo**
   - *Quién tiene acceso:* **Cualquier persona**
   - Implementar → copia la **URL que termina en `/exec`**.

> **Ojo al modificar `Code.gs` después:** usa *Implementar → Gestionar implementaciones → ✏️ → Versión: Nueva versión*.
> Así la URL se mantiene. Si haces una *nueva implementación*, la URL cambia y tendrás que ponerla otra vez en el celular.

## 2. Publicar la app en GitHub Pages

1. Crea un repositorio, por ejemplo `inventario`.
2. Sube `index.html`, `manifest.json`, `sw.js` y los 3 `icon-*.png`. **No subas `Code.gs`**: tiene la clave.
3. *Settings → Pages → Branch: main / root → Save*.
4. Quedará en `https://TU-USUARIO.github.io/inventario/`.

## 3. Instalar en el celular del tío

1. Abre esa dirección en **Chrome**.
2. La primera vez pide **Dirección del servidor** (la URL `/exec`) y la **Clave** → *Probar y guardar*.
3. Menú **⋮ → Instalar app** (o *Agregar a pantalla principal*).
   Queda con su ícono 📦 y abre a pantalla completa, como cualquier app.
4. En ⚙ puede elegir **letra Grande o Muy grande**.

### ¿Quieres un APK de verdad?
Entra a **pwabuilder.com**, pega la dirección de GitHub Pages → *Package for stores → Android* → descarga el APK.
Es la misma app empaquetada. No necesitas Android Studio.

---

## Cómo funciona

- **ID automático:** `P-0001`, `P-0002`… Si agregas una fila a mano en la hoja sin ID, la app se lo asigna sola.
- **Buscador:** busca por nombre (sin importar tildes ni mayúsculas) o por número. `12`, `p12` y `P-0012` encuentran lo mismo.
- **Cambiar cantidad:** con los botones −/+ y ±10 se registra como entrada o salida. Si escribe un número exacto, se registra como *conteo / corrección*.
- **No permite quedar en negativo.**
- **Anti-duplicados:** al crear un artículo, si el nombre se parece a uno que ya existe, se lo muestra para abrirlo en vez de repetirlo.
- **Sin señal en la fábrica:** los cambios se guardan en el celular y se envían solos al volver internet. Arriba aparece un aviso "⏳ / 📵".
- **Historial:** cada cambio queda en la hoja `Movimientos`, incluidas las ediciones hechas a mano en la hoja.
- **Borrar un artículo:** se hace en la hoja (borrando la fila). La app no tiene botón de borrar, para evitar accidentes.

## Columnas de la hoja `Articulos`

`ID | Nombre | Cantidad | Unidad | Precio | Creado | Actualizado`

Puedes agregar columnas propias a la derecha, como *Ubicación* o *Proveedor*. La app las ignora y no las borra.
No cambies los títulos de las 7 columnas.

## Seguridad

Para escribir en la hoja se necesitan la URL `/exec` y la clave.
La clave queda guardada en el celular, no en GitHub. Si se filtra, cámbiala en `Code.gs` y publica una *nueva versión*.
