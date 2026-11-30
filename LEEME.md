# Kartalia · Rust nativo para Android

Stack: **Rust + egui/eframe (OpenGL ES) sobre NativeActivity**, empaquetado con **cargo-apk** en GitHub Actions.
Sin HTML, WebView ni Chromium. Fuentes con tildes y emojis incluidas (no hay que subir binarios salvo la llave).

## Dónde va cada archivo (todo en la RAÍZ del repo, salvo el workflow)

```
tu-repo/
├── .github/workflows/build.yml   ← «Add file → Create new file», nombre con las barras, pegar el contenido de build.yml
├── Cargo.toml
├── Cargo.lock                    ← fija las versiones de las dependencias
├── lib.rs                        ← entrada (y android_main)
├── cards.rs                      ← DOMINIO: habilidades, pasivas, elementos, balance PC
├── game.rs                       ← DOMINIO: motor de combate (turnos, PA, dados, daño, DoT, muertes)
├── ai.rs                         ← IA (5 dificultades)
├── store.rs                      ← guardado en archivo de texto
├── ui.rs                         ← pantallas, editor, teclado en pantalla, ajustes
├── battle_ui.rs                  ← pantalla de batalla (dibujo, toques, ritmo de la IA)
├── version.txt                   ← solo el número, p. ej.  1.0
├── kartalia.keystore             ← llave de firma (misma en cada build → se puede actualizar encima)
└── icon.png                      ← opcional (tu icono); si no está, el workflow crea uno
```

## Pasos (desde el móvil)
1. Repo nuevo → **Add file → Upload files** → elige los 11 archivos sueltos (Cargo.toml, Cargo.lock, lib.rs, cards.rs, game.rs, ai.rs, store.rs, ui.rs, battle_ui.rs, version.txt, kartalia.keystore) y, si quieres, icon.png → Commit.
2. **Add file → Create new file** → nombre `.github/workflows/build.yml` → pega el contenido de `build.yml` → Commit.
3. Pestaña **Actions**: corre solo con cada commit (o «Run workflow»). Tarda ~10–15 min la primera vez.
4. Descarga el `.apk` desde **Releases** (descarga directa) o desde el artefacto del workflow.
5. Para sacar otra versión: edita `version.txt` (1.1, 1.2…) y haz commit. La firma es estable, así que se instala encima.

## Notas
- La llave `kartalia.keystore` (contraseña `kartalia-kenny`) es pública si el repo es público: sirve para actualizar sin conflictos, no para Google Play. Si prefieres, crea el secreto `KEYSTORE_PASSWORD` y sube tu propia llave con el mismo nombre.
- Probado en Linux: 20 tests (reglas, IA, guardado, ritmo de partida) y capturas de todas las pantallas en 392×820.
