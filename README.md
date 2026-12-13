# Respaldo de ofertas y subastas (Rutas Cars)

Sirve para que ofertas y subastas se puedan ver aunque las operadoras bloqueen Cloudflare durante los partidos.

## Qué está hecho (en Supabase, proyecto `rutas-cars`)

| Pieza | Estado |
|---|---|
| Tablas `respaldo_ofertas`, `respaldo_subastas` y `respaldo_estado` (solo lectura para el público) | Creadas y cargadas con los datos del 7-8/12: 87 ofertas y 1.004 subastas |
| Datos internos (beneficio, margen, coste, precio de compra) | Quitados de los anuncios: 69 ofertas los llevaban. La pasarela y la página los filtran siempre |
| Ofertas vendidas o retiradas | No se muestran: solo `disponible` y `reservada` |
| Almacén público `respaldo-fotos` | Creado (solo fotos de coches) |
| Pasarela `respaldo-sync` | Desplegada y probada. Sin la clave secreta rechaza todo (401) |
| Página `index.html` | Hecha y probada en ordenador y móvil. Pública, sin clave |
| Botón "Me interesa" (ofertas y subastas) | Funciona: guarda el mensaje en Supabase y abre WhatsApp con el texto ya escrito |

## Qué falta (con Raúl delante)

### 1. Clave secreta de la pasarela
- Generar una clave larga (32 caracteres o más), por ejemplo con `openssl rand -hex 32`.
- Guardarla en dos sitios, con el mismo nombre, `RESPALDO_SYNC_TOKEN`:
  - En Supabase: secretos de las Edge Functions (Claude abre el formulario y Raúl la pega).
  - En Cloudflare: secreto del Worker (`wrangler secret put RESPALDO_SYNC_TOKEN`).
- No pegarla nunca en el chat ni en el código.

### 2. Worker de Cloudflare: enviar los cambios
Añadir al Worker que gestiona ofertas y subastas:

```js
const RESPALDO_URL = "https://ygcuunshpfzhpqiwnugo.supabase.co/functions/v1/respaldo-sync";

async function enviarRespaldo(env, datos) {
  // datos = { ofertas: [...], subastas: [...], borrar: { ofertas: [ids], subastas: [ids] }, completo: false }
  try {
    const r = await fetch(RESPALDO_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json", "x-sync-token": env.RESPALDO_SYNC_TOKEN },
      body: JSON.stringify(datos),
    });
    if (!r.ok) console.log("respaldo:", r.status, await r.text());
  } catch (e) {
    console.log("respaldo no disponible:", e.message); // nunca debe romper la web principal
  }
}

// Al crear o editar una oferta (incluido el cambio de estado: reservada, vendida…):
//   ctx.waitUntil(enviarRespaldo(env, { ofertas: [oferta] }));
// Al borrar una oferta:
//   ctx.waitUntil(enviarRespaldo(env, { borrar: { ofertas: [id] } }));
// Al cargar subastas nuevas (en tandas de 300 como máximo):
//   ctx.waitUntil(enviarRespaldo(env, { subastas: tanda }));
//
// Y una vez cada hora (Cron Trigger), sincronización completa de ofertas:
//   enviarRespaldo(env, { ofertas: todasLasOfertasVigentes, completo: true })
//   ("completo" borra del respaldo las ofertas que ya no existen)
```

Formato de cada oferta: `id, codigo, marca, modelo, version, anio, km, motor, combustible, cv, precio_eur, equipamiento, anuncio_texto, fotos, videos_r2, estado, orden, created_at`.
Formato de cada subasta: `id, subastera, fecha_subasta, titulo, marca, modelo, anio, km, precio_aed, lote, foto_url, created_at`.

Las fotos que estén en Cloudflare R2 se copian solas a Supabase. Los vídeos no se copian.

Comprobar el estado en cualquier momento (sin clave): abrir
`https://ygcuunshpfzhpqiwnugo.supabase.co/functions/v1/respaldo-sync`.

### 3. Publicar la página FUERA de Cloudflare
- Recomendado: GitHub Pages (gratis). Subir `index.html` a un repositorio y activar Pages.
- En el DNS de `rutascars.es`, crear `respaldo` como CNAME hacia `<usuario>.github.io`.
- **Importante:** si el DNS está en Cloudflare, ese registro debe ir con la **nube gris (solo DNS)**. Con la nube naranja el tráfico vuelve a pasar por Cloudflare y se bloquea igual.

### 4. Bot
- Si la web principal no responde, el bot comparte `https://respaldo.rutascars.es`.

### 5. Avisos de "Me interesa"
Funciona ya, sin depender de Cloudflare:
- El cliente deja nombre, teléfono y un mensaje opcional, y se guarda en la tabla `respaldo_interesados` de Supabase.
- Después se le ofrece abrir WhatsApp con el mensaje ya escrito al 694 932 349, el número de los anuncios. Para cambiarlo, editar `WHATSAPP` en `index.html`.
- Si el envío falla, el cliente ve directamente el botón de WhatsApp.
- Freno anti-spam: como máximo 5 mensajes por teléfono a la hora y 200 en total. El público puede enviar, pero no leer los mensajes.

Falta que os llegue el aviso. Hay dos opciones; recomendado hacer las dos:
- **A. Supabase reenvía cada mensaje al Worker de Cloudflare.** El bloqueo es solo de las operadoras españolas: los servidores de Supabase, en Alemania, sí llegan a Cloudflare. Así el mensaje entra en vuestro sistema de siempre. Hace falta la dirección del Worker y una clave.
- **B. El bot escucha la tabla en Supabase** (en tiempo real) y avisa por WhatsApp al equipo. Funciona aunque Cloudflare esté caído también para el bot.

Mientras tanto, los mensajes se pueden ver en el panel de Supabase, en la tabla `respaldo_interesados`.

## Avisos
- La tabla original `ofertas` de Supabase sigue abierta a cualquiera con la clave pública y contiene el beneficio en los anuncios. Hay que cerrarla (apartado G del plan).
- Hay ofertas con textos mal generados por el bot (por ejemplo "Dodge Si es otro" o "Hacer un anuncio Dodge Charger"). Conviene revisarlas.
