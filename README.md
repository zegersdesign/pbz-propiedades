# PBZ Propiedades

Sitio de corretaje de propiedades de Patricio Berrios Zegers. Sitio estático publicado con GitHub Pages.

Powered by DojoLabs.

## Cómo agregar o editar una propiedad

Todas las propiedades están en `propiedades.json`. Cada una es un bloque como este:

```json
{ "titulo": "Casa con piscina", "ubicacion": "El Huinganal, Lo Barnechea", "precio": "UF 21.500",
  "tipo": "casa", "sector": "lo barnechea", "operacion": "venta",
  "dorm": 6, "banos": 5, "m2": 300, "img": "casa.svg" }
```

| Campo | Valores |
|---|---|
| `tipo` | `casa`, `departamento`, `sitio`, `parcela` |
| `operacion` | `venta`, `arriendo`, `temporal` |
| `sector` | comuna tal como se verá en el buscador (ej. `Lo Barnechea`, `Pucón`); una comuna nueva aparece sola |
| `img` | nombre de un archivo en `img/` (`casa.svg`) o ruta completa (`/pbz-propiedades/img/foto.jpg`, lo que guarda el panel) |
| `dorm`, `banos` | `0` para sitios (no se muestran) |

Al guardar y subir el cambio a `main`, GitHub Pages publica la nueva versión en uno o dos minutos.

## Panel de edición (Pages CMS)

1. Entra a https://app.pagescms.org con tu cuenta de GitHub.
2. Instala la app de GitHub de Pages CMS y dale acceso al repositorio `pbz-propiedades`.
3. Abre el repositorio: en **Propiedades** puedes agregar, editar, reordenar y borrar fichas, y subir fotos.
4. Cada guardado es un commit en `main`; GitHub Pages publica en uno o dos minutos.

La configuración del panel está en `.pages.yml`.

## Contenido de ejemplo

Las propiedades, testimonios, WhatsApp y correo actuales son de **ejemplo**: reemplazarlos por los reales.
