# HYPEVERSE

HypeVerse puede funcionar de dos maneras:

- **Modo local:** guarda cuentas, reseñas y actividad en este navegador. No se sincroniza con otros dispositivos.
- **Modo Supabase:** permite conectar inicio de sesión y datos compartidos en línea.

## Conectar Supabase

Este proyecto ya incluye el esquema de base de datos en `supabase-schema.sql` y el archivo de configuración en `config.js`. Para conectarlo:

1. Crea un proyecto en tu cuenta de Supabase.
2. En el proyecto, abre **SQL Editor**, pega el contenido de `supabase-schema.sql` y ejecútalo.
3. En **Connect** o **Settings → API Keys**, copia la URL del proyecto y su clave **Publishable** (`sb_publishable_…`). La clave publicable está hecha para usarse en el navegador. Nunca uses ni compartas la clave **Secret** (`sb_secret_…`).
4. En `config.js`, coloca esos dos valores en `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY`.
5. Abre HypeVerse desde una página HTTPS para crear una cuenta y revisar el acceso.

La configuración actual está vacía, así que el sitio sigue en modo local hasta que se conecte un proyecto real. No hay un proyecto de Supabase asociado todavía.

## Publicar en GitHub Pages

Sube el contenido completo de esta carpeta a la raíz de un repositorio, abre **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/(root)`, y guarda. Supabase Auth debe tener permitida la dirección publicada en sus ajustes de URL.
