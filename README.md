# Sitio web de LYARA

Sitio estático, adaptable y preparado para publicarse con GitHub Pages en **https://hellolyara.com**.

## Datos configurados

- Dominio: `hellolyara.com`
- Usuario de GitHub: `valeskadeleontorres`
- WhatsApp: `+52 246 221 1017`
- Enlace directo: `https://wa.me/522462211017`

## Incluye

- Diseño adaptable para celular, tableta y computadora.
- Menú móvil y navegación de una sola página.
- Animaciones suaves con respeto a `prefers-reduced-motion`.
- Secciones de propósito, misión, visión, servicios, método, valores y contacto.
- Botón de WhatsApp.
- SEO técnico básico: metadatos, Open Graph, JSON-LD, `robots.txt` y `sitemap.xml`.
- Página 404, íconos, manifiesto web y archivo `CNAME`.

## Datos pendientes

Para activar más botones de redes sociales, agrega después las URL reales de Instagram, Facebook y LinkedIn. No se incluyeron direcciones inventadas. También falta definir un correo corporativo si LYARA tendrá uno.

## Probar en tu computadora

Puedes abrir `index.html` directamente. Para una prueba más fiel:

```bash
python -m http.server 8000
```

Después abre `http://localhost:8000`.

## Publicar en GitHub Pages

1. Inicia sesión en GitHub con `valeskadeleontorres`.
2. Crea un repositorio público. Puedes llamarlo `hellolyara` o `hellolyara.com`.
3. Sube **el contenido de esta carpeta** a la raíz del repositorio.
4. Ve a `Settings` → `Pages`.
5. En `Build and deployment`, elige `Deploy from a branch`.
6. Selecciona la rama `main` y la carpeta `/(root)`.
7. Guarda y espera a que termine la publicación.

## Conectar hellolyara.com

El archivo `CNAME` ya contiene:

```text
hellolyara.com
```

En GitHub, entra a `Settings` → `Pages` → `Custom domain`, escribe `hellolyara.com` y guarda.

### DNS del dominio principal

En el proveedor donde compraste el dominio, agrega estos cuatro registros `A` con nombre o host `@`:

```text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

### DNS para www

Agrega este registro:

```text
Tipo: CNAME
Nombre/Host: www
Destino: valeskadeleontorres.github.io
```

El destino no debe incluir `https://` ni el nombre del repositorio.

Cuando GitHub valide los DNS, activa `Enforce HTTPS` en `Settings` → `Pages`.

## SEO después de publicar

Registra `hellolyara.com` en Google Search Console y envía este sitemap:

```text
https://hellolyara.com/sitemap.xml
```

## Estructura

```text
lyara-website/
├── index.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── manifest.webmanifest
├── CNAME
├── .nojekyll
└── assets/
    ├── css/styles.css
    ├── js/main.js
    └── img/
```
