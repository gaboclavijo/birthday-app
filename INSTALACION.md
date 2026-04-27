# 📱 Cómo instalar la app de Cumpleaños en tu Android

## Opción 1: Usar GitHub Pages (La más fácil - RECOMENDADA)

### Paso 1: Crear una cuenta en GitHub
1. Ve a [github.com](https://github.com)
2. Haz clic en "Sign up" (si no tienes cuenta)
3. Completa el registro

### Paso 2: Crear un repositorio
1. Haz clic en el "+" en la esquina superior derecha
2. Selecciona "New repository"
3. Nombre: `birthday-app`
4. Selecciona "Public"
5. Haz clic en "Create repository"

### Paso 3: Subir los archivos
1. Haz clic en "uploading an existing file"
2. Sube estos 3 archivos:
   - `birthday_app.html` (renombra a `index.html`)
   - `manifest.json`
   - `sw.js`

### Paso 4: Activar GitHub Pages
1. Ve a "Settings" (engranaje)
2. En la izquierda, selecciona "Pages"
3. En "Source", selecciona "main" branch
4. Haz clic en "Save"
5. Espera 1-2 minutos
6. Verás un link como: `https://tuusuario.github.io/birthday-app/`

### Paso 5: Instalar en Android
1. Abre el link en Chrome en tu teléfono
2. Verás un banner que dice "Instalar como app"
3. Haz clic en "Instalar ahora"
4. ¡Listo! La app aparecerá en tu pantalla de inicio

---

## Opción 2: Hosting local (Para probar primero)

Si quieres probar antes de subirlo a GitHub:

1. **Descarga los 3 archivos:**
   - birthday_app.html
   - manifest.json
   - sw.js

2. **En tu computadora:**
   - Crea una carpeta llamada `birthday-app`
   - Pon los 3 archivos dentro
   - Renombra `birthday_app.html` a `index.html`

3. **Abre un servidor local:**
   - Windows: Descarga [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) en VS Code
   - Mac/Linux: Abre terminal en la carpeta y ejecuta:
     ```bash
     python3 -m http.server 8000
     ```
   - Abre en navegador: `http://localhost:8000`

4. **En Android:**
   - Si está en tu red local, obtén la IP de tu computadora (ipconfig en Windows o ifconfig en Mac/Linux)
   - En Chrome Android, ve a: `http://TU_IP:8000`
   - Haz clic en "Instalar"

---

## ✅ Características de la PWA

- ✓ Se instala como app nativa en Android
- ✓ Funciona sin conexión a internet
- ✓ Los datos se guardan localmente en tu teléfono
- ✓ Notificaciones en pantalla
- ✓ Exportación a Google Calendar
- ✓ Ligera y rápida

---

## 🔄 Actualizar la app

Si cambios el código después:
1. Ve a GitHub
2. Edita los archivos
3. Los cambios se actualizan automáticamente en tu teléfono (en unos segundos)

---

## ⚙️ Solución de problemas

**No aparece el banner de instalación:**
- Asegúrate de que usas Chrome (no Safari)
- La app debe estar en HTTPS (GitHub Pages lo provee)
- Recarga la página (Ctrl+R o Cmd+R)

**La app se congela:**
- Limpia el caché: Ajustes > Aplicaciones > Chrome > Almacenamiento > Borrar caché

**Los datos no se guardan:**
- Comprueba que no estés en modo incógnito
- Verifica los permisos de almacenamiento

---

## 📞 Soporte

Si tienes problemas, abre una issue en GitHub o contacta directamente.
