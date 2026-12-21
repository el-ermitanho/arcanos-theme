<p align="center"><img src="https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/icono.png" alt="Arcanos Theme" width="110"></p>

# Arcanos Theme

Temas de color para **VS Code**, **Kiro** y otros editores compatibles, inspirados en los **Arcanos Mayores** del tarot. Cada carta tiene su paleta; todas parten del duotono del mazo: azul noche `#1f2a5c` y durazno `#f4a582`.

*Color themes for VS Code and Kiro inspired by the tarot's Major Arcana — four dark and three light variants, contrast-checked.*

## Las cartas

| Tema | Tipo | Idea |
|---|---|---|
| **Arcanos** | oscuro | El duotono del mazo: azul noche y durazno. |
| **Arcanos Claro** | claro | El mismo duotono de día: papel cálido, tinta noche y durazno oscurecido. |
| **XVIII · La Luna** | oscuro | Noche profunda y luz de plata: los ciclos. |
| **XVII · La Estrella** | oscuro | Agua clara bajo una estrella dorada. |
| **IX · El Ermitaño** | oscuro, suave | Penumbra cálida y la luz del farol: contraste suave para largas horas. |
| **XIX · El Sol** | claro | Mañana cálida: claro, dorado y legible. |
| **III · La Emperatriz** | claro | Jardín al mediodía: verde, marfil y rosa. |

### Arcanos
![Arcanos](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/arcanos.png)

### Arcanos Claro
![Arcanos Claro](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/arcanos-claro.png)

### XVIII · La Luna
![La Luna](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/la-luna.png)

### XVII · La Estrella
![La Estrella](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/la-estrella.png)

### IX · El Ermitaño
![El Ermitaño](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/el-ermitano.png)

### XIX · El Sol
![El Sol](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/el-sol.png)

### III · La Emperatriz
![La Emperatriz](https://raw.githubusercontent.com/el-ermitanho/arcanos-theme/main/images/la-emperatriz.png)

## Instalar

- **VS Code** (Marketplace): Extensiones (`Ctrl+Shift+X`) → busca **Arcanos Theme** → Instalar. O en la web: <https://marketplace.visualstudio.com/items?itemName=el-ermitanho.arcanos-theme>.
- **Kiro / VSCodium / Cursor** (Open VSX): Extensiones (`Ctrl+Shift+X`) → busca **Arcanos Theme** → Instalar. O en la web: <https://open-vsx.org/extension/el-ermitanho/arcanos-theme>.
- **Archivo `.vsix`**: descárgalo de [Releases](https://github.com/el-ermitanho/arcanos-theme/releases) y en el editor: `Ctrl+Shift+P` → *Extensions: Install from VSIX…*.

Luego elige la carta: `Ctrl+K` `Ctrl+T` → **Arcanos · …**

### Fuente recomendada

Los temas están pensados para **[JetBrains Mono](https://www.jetbrains.com/lp/mono/)** (gratuita, con ligaduras), la misma fuente de código de Arcanos UI. Instálala y en `settings.json`:

```json
"editor.fontFamily": "'JetBrains Mono', Consolas, monospace",
"editor.fontLigatures": true
```

## Legibilidad

Cada paleta se revisa al generar los temas (`npm run generar` falla si no cumple):
- texto normal ≥ **7:1** sobre el editor, la barra lateral y los paneles;
- colores del código ≥ **4,5:1** (WCAG AA), también sobre la línea actual;
- comentarios ≥ **3:1** (van en cursiva y más tenues a propósito).

## Cómo está hecho

- `paletas.json`: una paleta por carta (fondos, texto, acento y 12 colores de sintaxis).
- `scripts/generar.mjs`: convierte cada paleta en `themes/<carta>-color-theme.json` (colores del editor, terminal, git, corchetes, colores semánticos) y revisa el contraste.
- `scripts/capturas.mjs`: genera las capturas con [Shiki](https://shiki.style) y Playwright.
- Publicación: en cada push a `main`, si la versión de `package.json` no tiene release, GitHub Actions empaqueta el `.vsix`, lo publica en **Open VSX** y crea la release `v<versión>`.

¿Quieres otra carta? Agrega su paleta a `paletas.json` y corre `npm run generar`.

Licencia MIT · Parte del mazo de [el-ermitanho](https://github.com/el-ermitanho).
