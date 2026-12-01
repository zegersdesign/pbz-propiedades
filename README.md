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
| `sector` | en minúsculas y sin tildes, igual que en el buscador de `index.html` (ej. `lo barnechea`, `pucon`) |
| `img` | nombre de un archivo dentro de `img/` |
| `dorm`, `banos` | `0` para sitios (no se muestran) |

Al guardar y subir el cambio a `main`, GitHub Pages publica la nueva versión en uno o dos minutos.

## Contenido de ejemplo

Las propiedades, testimonios, WhatsApp y correo actuales son de **ejemplo**: reemplazarlos por los reales.
