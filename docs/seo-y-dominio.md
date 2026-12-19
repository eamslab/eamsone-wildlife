# SEO y dominio propio

## Qué ya tiene la página
- Título y descripción con las búsquedas clave: *fotógrafo de fauna*, *diseñador gráfico*, *Barranquilla*, *Edgar Molina*, *EAMSONE* (en los 6 idiomas).
- Datos estructurados (schema.org `Person` + `ProfilePage`): nombre, alias, profesiones, ciudad, universidad, premios e Instagram. Así Google entiende que EAMSONE y Edgar Andrés Molina Sanjuan son la misma persona.
- Vista previa al compartir el enlace (WhatsApp, Facebook, X): imagen de portada, título y descripción.
- `sitemap.xml`, `robots.txt` (la carpeta `/tv/` queda fuera de los buscadores) y favicon.
- Los buscadores siempre ven la página en español, aunque su navegador esté en inglés.

## Paso 1 · Google Search Console (hacerlo ya, es gratis)
1. Entra a https://search.google.com/search-console con tu cuenta de Google.
2. Elige **Prefijo de URL** y escribe `https://eamslab.github.io/eamsone-wildlife/`.
3. En verificación elige **Etiqueta HTML** y copia el código `content="..."`. Pásamelo y lo agrego a la página.
4. Ya verificado: **Sitemaps** → envía `sitemap.xml`. Luego **Inspección de URL** → **Solicitar indexación**.
5. Repite lo mismo en Bing Webmaster Tools (https://www.bing.com/webmasters), que puede importar desde Search Console. Bing también alimenta a DuckDuckGo y ChatGPT Search.

## Paso 2 · Comprar el dominio
- Ideal: `eamsone.com`. Alternativas: `eamsone.co` (Colombia), `edgarmolina.com`, `eamsonephoto.com`.
- Registradores recomendados: Cloudflare Registrar, Porkbun o Namecheap (precio de costo, sin cobros escondidos por la privacidad de WHOIS).
- Evita paquetes con "hosting": GitHub Pages ya es tu hosting gratuito.

## Paso 3 · Conectar el dominio a GitHub Pages
En el panel DNS del registrador:

| Tipo  | Nombre | Valor |
|-------|--------|-------|
| A     | @      | 185.199.108.153 |
| A     | @      | 185.199.109.153 |
| A     | @      | 185.199.110.153 |
| A     | @      | 185.199.111.153 |
| CNAME | www    | eamslab.github.io |

Después avísame: agrego el archivo `CNAME`, cambio todas las direcciones de este repositorio al nuevo dominio (canonical, sitemap, robots, datos estructurados) y activas **Enforce HTTPS** en *Settings → Pages*. La dirección vieja redirige sola a la nueva, así que no pierdes los enlaces que ya compartiste.

Con dominio propio conviene crear en Search Console una propiedad de tipo **Dominio** (verificación con un registro TXT en el DNS).

## Paso 4 · Lo que más pesa fuera del código
- **Enlaces hacia tu página**: pon la URL en la bio de Instagram, Facebook, TikTok, YouTube, LinkedIn, Behance y eBird/iNaturalist si los usas. Pide a los medios que te entrevistaron (El Heraldo, Zona Cero, Impacto News) y a los concursos que enlacen tu página.
- **Perfil de Google Business** (opcional, como "Fotógrafo" o "Diseñador gráfico" en Barranquilla) para aparecer en Google Maps y búsquedas locales.
- **Mismo nombre en todas partes**: "EAMSONE · Edgar Molina".
- **Contenido nuevo** con regularidad (fotos con nombre de especie y lugar ayudan en Google Imágenes).

Ojo: aparecer en Google toma de unos días a unas semanas, y posicionarse en búsquedas generales como "fotógrafo Barranquilla" toma meses y depende sobre todo de los enlaces externos.
