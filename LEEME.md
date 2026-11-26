# Informe privado ELS–Kaufmann

Este proyecto se publica como un Worker nuevo llamado `els-kaufmann-informe-privado`.
Consulta las dos bases existentes con sentencias `SELECT`. El proyecto carece de
rutas de escritura y de migraciones. El botón **Actualizar datos** consulta las
bases una vez por clic. Las consultas cuentan para las cuotas de D1.

## 1. Identifica las dos bases existentes

En Cloudflare, abre **Storage & databases → D1** o revisa **Settings → Bindings**
en cada tablero para comprobar qué base usa. Copia sus identificadores reales
**Database ID**. Los nombres esperados son:

| Tablero | Base | Variable del informe |
|---|---|---|
| Zetros | `zetros-ctz15-v4` | `ZETROS_DB` |
| Arocs | `arocs-cta60` | `AROCS_DB` |

Extrae el ZIP. Abre `wrangler.jsonc` del informe en Bloc de notas. Sustituye
`REEMPLAZA_UUID_ZETROS` y `REEMPLAZA_UUID_AROCS` por los respectivos identificadores,
conservando las comillas. Si el nombre real de alguna base difiere, ajusta
también su campo `database_name`. Usa las bases existentes.

## 2. Publica únicamente el Worker nuevo

Con Node.js LTS instalado, abre en el Explorador la carpeta donde está
`wrangler.jsonc`, escribe `powershell` en la barra de dirección y presiona Enter.
Ejecuta estos comandos uno por uno. Autoriza Wrangler en el navegador cuando
te lo pida.

```powershell
npx.cmd wrangler@4.166.0 login
npx.cmd wrangler@4.166.0 deploy --no-x-provision
```

La publicación debe indicar `els-kaufmann-informe-privado` y mostrar las dos
bases existentes. El informe responde con acceso denegado mientras falte la
configuración del siguiente paso.

## 3. Autorízate en Cloudflare Access

1. En **Workers & Pages**, abre **els-kaufmann-informe-privado → Access**. Activa
   Access para **All traffic** de ese Worker. Si Cloudflare pide configurar
   Zero Trust, completa esa configuración primero. Aplica Access únicamente al
   Worker del informe.
2. Configura una política **Allow** con **Include → Emails** y agrega solamente
   tu correo. Puedes usar el método de inicio de sesión de tu cuenta o configurar
   **One-time PIN** en Zero Trust para recibir un código por correo.
3. En **Zero Trust → Access controls → Applications**, abre la aplicación de
   Access asociada a este Worker y copia su **Application Audience (AUD)**.
4. Vuelve a **els-kaufmann-informe-privado → Settings → Runtime variables and secrets**.
   Para **Production**, agrega `REPORT_EMAIL` con ese mismo correo y
   `REPORT_ACCESS_AUD` con el identificador de la aplicación. Puedes agregarlas
   como variables de texto. Guarda con **Add variable and deploy**.
5. Abre la URL del informe en incógnito. Confirma primero que pide iniciar
   sesión y después entra con tu correo. Verifica que aparecen ambos proyectos
   y compara los totales con los tableros originales.

## Uso

- **Puntos con comentarios** muestra el comentario más reciente por revisión.
  Haz clic en el punto para ver todos los comentarios y fotos de avance.
- **Puntos reabiertos** mantiene los puntos que volvieron a pendiente aunque
  hoy estén solucionados. El detalle muestra cada cierre y reapertura.
- Filtra por **proyecto**, **VIN** y **estado**. Elegir un VIN muestra su avance.
  Las fotos de referencia del Excel quedan fuera del conteo de evidencia.
- El avance de Zetros se calcula sobre 2.310 revisiones y el de Arocs sobre 3.328,
  según los catálogos usados en los tableros actuales.

Referencias de Cloudflare

- https://developers.cloudflare.com/workers/configuration/cloudflare-access/
- https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/
