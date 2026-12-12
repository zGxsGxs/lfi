# LFI · Fútbol para todos

App web móvil de la Liga de Fútbol Inclusivo. El público la abre desde el navegador, sin cuenta, y ve los resultados en tiempo real. Los organizadores entran con email y contraseña para publicar.

- Alojamiento: GitHub Pages (gratis).
- Datos y acceso: Firebase (plan gratuito Spark): Firestore y Authentication.
- `config.js`: configuración pública del proyecto de Firebase.
- `firestore.rules`: reglas de seguridad (lectura pública, escritura solo para organizadores). Se pegan en Firebase › Firestore › Reglas.
- `seed.json`: datos iniciales (equipos, escudos y jornadas). Se cargan desde la app con el botón «Cargar datos iniciales de la liga» la primera vez.
