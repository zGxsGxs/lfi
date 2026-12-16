# LFI · Fútbol para todos

App web móvil de la Liga de Fútbol Inclusivo. El público la abre desde el navegador, sin cuenta, y ve los resultados en tiempo real. Los organizadores entran con email y contraseña para publicar.

- Alojamiento: GitHub Pages (gratis).
- Datos y acceso: Firebase (plan gratuito Spark): Firestore y Authentication.
- `config.js`: configuración pública del proyecto de Firebase.
- `firestore.rules`: reglas de seguridad. Se pegan en Firebase › Firestore › Reglas, cambiando `ORGANIZADOR@EMAIL.COM` por el email de la administración total.

## Cuentas y actas digitales

- **Administración total** (el email de las reglas): puede hacerlo todo. Gestiona las cuentas en ⚙ › Cuentas y permisos.
- **Organizadores** (rol interno `anotador`): solo ponen resultados (goles, empezar y finalizar partidos) y descargan actas. Se pueden asignar a partidos concretos o a campos de una jornada («👤 Asignar organizadores»). Un organizador solo edita los partidos que tiene asignados y mientras su acta no tenga ninguna validación.
- En las actas, el resultado publicado y las validaciones de la administración salen como «Nombre (Organizador)». La administración total pone su nombre en ⚙ › Tu nombre en las actas.
- **Entrenadores**: varios por club, cada uno con los equipos que puede validar. Validan o reclaman el acta de sus partidos desde «Mis actas».
- Al crear una cuenta, la persona recibe un email de Firebase para elegir su contraseña.
- Actas: se activan en 📝 Actas indicando desde qué fecha se piden. Cada partido finalizado queda «Pendiente de validar» hasta que valida un entrenador de cada club. La administración puede validar en nombre de un club como último recurso, con motivo y comentario, y eso figura en el acta. También puede validar de una vez todas las pendientes de una jornada (por ejemplo, «Acta realizada en papel»). Si se corrige el resultado, las validaciones se reinician. El acta se descarga en PDF (imprimir › Guardar como PDF).
- Datos en Firestore: `cuentas/{email}` (rol, nombre, club, equipos) y `actas/{categoría}_{partido}`.
- `seed.json`: datos iniciales (equipos, escudos y jornadas). Se cargan desde la app con el botón «Cargar datos iniciales de la liga» la primera vez.
