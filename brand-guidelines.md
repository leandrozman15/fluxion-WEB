# FluxiON Brand Guidelines

## Paleta principal

| Rol | Tono | HEX | Uso |
| --- | --- | --- | --- |
| Fondo base | Soft Canvas | #F8FAFC | Lienzo principal |
| Superficie | Pure Card White | #FFFFFF | Tarjetas y modales |
| Bordes | Subtle Slate | #E2E8F0 | Divisores y marcos |
| Texto principal | Deep Slate | #0E1726 | Titulares y texto de máxima jerarquía |
| Texto secundario | Muted Slate | #475569 | Descripciones y metadatos |
| Primario | Fluxion Blue | #1565C0 | CTA principal, enlaces y foco |
| Primario claro | Blue | #1E88E5 | Estados informativos y destellos sutiles |

## Logo

- Logo principal: `public/fluxion-logo.png` (fondos claros) y `public/fluxion-logo-blanco.png` (fondos oscuros).
- Colores de la X: azul #1E88E5, verde #58C234, naranja #F7A21B, violeta #7B3FD1.

## Acentos por ecosistema

| Versión | Acento | Badge |
| --- | --- | --- |
| Fluxion Edu | #7B3FD1 | #F3EDFC |
| Fluxion Industrial | #C2570C | #FDF1E7 |
| Fluxion Logistic | #1565C0 | #EAF3FC |
| Fluxion Sport | #2F9E2A | #EEF8EA |
| Desarrollos a medida / Labs | #F7A21B | #FFFBEB |

## Botones

- Primario: fondo #1565C0, texto #FFFFFF, hover #0D4F9C.
- Secundario: fondo #1E88E5, texto #FFFFFF.

## Estados

- Exito: #10B981
- Advertencia: #F59E0B
- Error: #EF4444
- Informacion: #3B82F6

## Tipografia

- Títulos: Manrope
- Cuerpo e interfaz: DM Sans

## Composicion visual

- Distribución recomendada: 60% neutros claros, 30% estructura y texto slate, 10% acentos funcionales.
- Tarjetas: radio de hasta 8 px, bordes sutiles y sombras suaves.
- Iconografia: lineal y simple.
- Los acentos se reservan para CTA, badges de versión y destellos discretos.

## Implementacion web

1. Cargar Manrope y DM Sans desde Google Fonts.
2. Importar `brand-tokens.css` al inicio de tu app.
3. Construir componentes base (`.btn-primary`, `.btn-secondary`, `.card`) usando tokens.
4. Evitar mezclar nuevos colores sin mapeo a variables.
