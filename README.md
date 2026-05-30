# Panel de Leads · WhatsApp

Página web estática para contactar leads vía WhatsApp con plantilla personalizable y filtros por etapa/propietario. Cargas un CSV exportado de tu CRM, te genera el panel al instante.

## Cómo se usa

1. Abre la página
2. Arrastra el CSV (o haz clic para seleccionarlo)
3. Ajusta el mensaje plantilla y los filtros
4. Click en **Abrir WhatsApp** para cada lead — se abre el chat con el mensaje ya escrito, tú revisas y envías
5. Marca como "contactado" para llevar registro

Los datos quedan solo en el navegador (`localStorage`). No se suben a ningún servidor. Si recargas la página, ves el último estado cargado.

## Columnas esperadas en el CSV

Detecta automáticamente (admite con o sin tildes):

- `Nombre` (requerida)
- `Etapa` — para filtros y badges
- `Propietario` — para filtros y badges
- `Teléfono` o `Número de WhatsApp` — para el link wa.me
- `Correo electrónico` — opcional, se muestra en cada lead
- `Fecha de creación` — opcional

## Desplegar en GitHub Pages (3 pasos)

1. **Crear repo:** ve a [github.com/new](https://github.com/new), crea un repo (ej. `panel-leads`). Puede ser público o privado.
2. **Subir el archivo:** arrastra `index.html` al repo (botón "uploading an existing file" o `git push`).
3. **Activar Pages:** en el repo → `Settings` → `Pages` → en *Source* elige `Deploy from a branch` → `main` / `/ (root)` → `Save`.

En 1-2 minutos el panel estará en `https://TU-USUARIO.github.io/panel-leads/`.

## Subdominio propio (opcional)

Si quieres que viva en `leads.tudominio.com`:

1. En tu proveedor de DNS, agrega un registro **CNAME**: `leads` → `TU-USUARIO.github.io`
2. En GitHub: `Settings` → `Pages` → *Custom domain* → escribe `leads.tudominio.com` → `Save`
3. Espera unos minutos a que GitHub verifique el dominio y emita el certificado SSL

## Actualizar el panel después

Si quieres cambios al panel (diseño, nuevas features), simplemente edita `index.html` directo desde la web de GitHub o haz `git push` — Pages redesplega solo en ~30 segundos.

## Notas

- El panel pre-marca como "contactado" cualquier lead cuya etapa en el CSV sea exactamente `Contactado`.
- Si un número viene mal formateado (ej. `+560...` con cero extra), se corrige automáticamente y se muestra un ⚠ para que verifiques.
- Si la etapa o propietario de un lead no existe (CSV con valores nuevos), aparecen automáticamente como pills nuevos en los filtros.
