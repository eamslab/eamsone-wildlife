# Sección de Instagram: cómo se actualiza

La sección **04 — Instagram** de la página muestra tu perfil (@eamsone), seguidores, publicaciones, primero los reels y después las fotos. Cada reel o foto abre la **app de Instagram** en el celular (en computador abre una pestaña nueva).

## Opción A · Manual (ya funciona)

Los datos salen del archivo `instagram.json` y las miniaturas de la carpeta `ig/`.
Para actualizar los números basta con editar `seguidores` y `publicaciones` en `instagram.json`.
Para cambiar un reel, se pone el código del enlace (lo que va después de `/reel/`) y su imagen en `ig/`.

## Opción B · Automática (recomendada)

Así la página se actualiza sola con tus últimos reels y tus seguidores, usando el mismo Apps Script de Google que ya carga la galería.

1. En Instagram, cambia tu cuenta a **cuenta profesional → Creador de contenido** (Configuración → Tipo de cuenta y herramientas).
2. En https://developers.facebook.com crea una app tipo *Business*, añade el producto **Instagram → API con inicio de sesión de Instagram** y genera un **token de acceso** para @eamsone.
3. En el Apps Script: *Configuración del proyecto → Propiedades del script* → añade `IG_TOKEN` con ese token.
4. Pega este código en el Apps Script y, dentro de tu `doGet`, añade `instagram: getInstagram()` al objeto que devuelves (junto a `gallery`, `wallpapers` y `contact`).

```js
function getInstagram() {
  const cache = CacheService.getScriptCache();
  const hit = cache.get('ig');
  if (hit) return JSON.parse(hit);
  const props = PropertiesService.getScriptProperties();
  const token = props.getProperty('IG_TOKEN');
  if (!token) return null;
  try {
    const api = 'https://graph.instagram.com/';
    const me = JSON.parse(UrlFetchApp.fetch(api + 'me?fields=username,followers_count,media_count,profile_picture_url&access_token=' + token).getContentText());
    const media = JSON.parse(UrlFetchApp.fetch(api + 'me/media?limit=40&fields=media_type,media_product_type,thumbnail_url,media_url,permalink,timestamp,caption&access_token=' + token).getContentText()).data || [];
    const code = m => (m.permalink.match(/\/(?:p|reel|tv)\/([^/]+)/) || [])[1];
    const item = m => ({ codigo: code(m), imagen: m.thumbnail_url || m.media_url, fecha: (m.timestamp || '').slice(0, 10), texto: (m.caption || '').split('\n')[0].slice(0, 90) });
    const out = {
      usuario: me.username,
      avatar: me.profile_picture_url,
      rol: 'Fotógrafo de fauna silvestre · Creador de contenido',
      seguidores: me.followers_count,
      publicaciones: me.media_count,
      reels: media.filter(m => m.media_product_type === 'REELS').slice(0, 8).map(item),
      fotos: media.filter(m => m.media_product_type !== 'REELS').slice(0, 6).map(item)
    };
    cache.put('ig', JSON.stringify(out), 3600); // 1 hora
    return out;
  } catch (e) {
    return null; // si falla, la página usa instagram.json
  }
}

// Renueva el token (dura 60 días). Crea un activador semanal para esta función.
function refreshInstagramToken() {
  const props = PropertiesService.getScriptProperties();
  const r = JSON.parse(UrlFetchApp.fetch('https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=' + props.getProperty('IG_TOKEN')).getContentText());
  if (r.access_token) props.setProperty('IG_TOKEN', r.access_token);
}
```

5. *Implementar → Gestionar implementaciones → Editar → Nueva versión*. La URL del Apps Script no cambia, así que la página no necesita más cambios.

El token se queda guardado en Google, nunca en la página pública.
