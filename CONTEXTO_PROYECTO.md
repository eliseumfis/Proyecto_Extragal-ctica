# Proyecto de investigación: gas molecular y fuentes polvorientas en COSMOS (ALMA + JWST)

> Resumen de todo lo avanzado hasta el **17 de diciembre de 2026**, para continuar en un proyecto nuevo.
> Si copias este archivo a la carpeta del nuevo proyecto con el nombre `CLAUDE.md`, Claude lo leerá automáticamente al iniciar cada sesión.

---

## 1. Contexto general

- Estudiante que **recién empieza** un proyecto de investigación en astronomía con un profesor.
- Línea de trabajo: datos de **ALMA Banda 4 (MORA / Ex-MORA)** y **JWST/NIRCam (PRIMER-COSMOS)** en el campo **COSMOS**.
- El profesor mencionó trabajar con los **cubos espectrales de ALMA**. Todavía falta confirmar el enfoque exacto y el acceso a los cubos.
- Paper de referencia principal: **Catán et al. (2026), A&A 714, A432**, *"The Extended Mapping Obscuration to Reionization with ALMA (Ex-MORA) survey: A molecular gas line search"* (doi:10.1051/0004-6361/202661568).
  - PDF original: `C:\Users\USER\Downloads\aa61568-26.pdf`
  - Guía explicativa en español (12 páginas): `Guia_Catan2026_ExMORA.pdf`, en esta misma carpeta.
- Preferencias: explicaciones **en español**, paso a paso y con fundamentos, porque el estudiante está aprendiendo el área.

---

## 2. Entorno de trabajo (Windows 11 + WSL)

### WSL / Ubuntu
- **Ubuntu 26.04 LTS** en WSL2 (versión de WSL 2.6.3), reinstalado desde cero en el **disco D**: `D:\WSL\Ubuntu` (`ext4.vhdx`).
- Se desinstaló la app "Ubuntu" de la Microsoft Store, así que `ubuntu.exe` ya no existe.
- Para entrar: `wsl -d Ubuntu`, o la pestaña **Ubuntu** de Windows Terminal (perfil `source: Microsoft.WSL`).
- Problema resuelto anteriormente: la carpeta `%USERPROFILE%\AppData\Local\Microsoft\WindowsApps` faltaba en el PATH del usuario.

### Windows Terminal (`settings.json`)
- Se eliminó el perfil antiguo de Canonical y la referencia al esquema `Ubuntu-ColorScheme`, que ya no existe.
- Perfil Ubuntu (`Microsoft.WSL`): esquema **Tokyo Night**, fuente **JetBrainsMono Nerd Font** (tamaño 11), opacidad 90 % con acrílico, `startingDirectory: ~`.
- La fuente JetBrainsMono Nerd Font **había que instalarla en Windows** (desde nerdfonts.com). Verificar que esté instalada.

### Personalización de la terminal en Linux
- **Starship** instalado; prompt `~ ❯` con `eval "$(starship init bash)"` en `~/.bashrc`.
- **fastfetch** instalado.
- Opcional pendiente: copiar `starship.toml` y la configuración de fastfetch desde el PC con Ubuntu nativo (Ptyxis, tema parecido a Tokyo Night).

---

## 3. CARTA (visor de datos astronómicos)

- El PPA `ppa:cartavis-team/carta` **no tiene paquetes para Ubuntu 26.04** (error 404). Se eliminó y se usa el **AppImage**.
- AppImage: `~/apps/carta.AppImage`, extraído de `carta.AppImage.x86_64.tgz` (descargado desde cartavis.org).
- Dependencias: `libfuse2t64` y `wslu` (para `wslview`).
- Función en `~/.bashrc`:
  ```bash
  carta() {
      ~/apps/carta.AppImage --browser wslview "${@:-$HOME}"
  }
  ```
- Uso: `carta ~/galaxias`. Abre el navegador de Windows automáticamente. Se cierra con **Ctrl + C** en la terminal, o con `pkill -f carta`.
- Workspace guardado en CARTA: **File → Save workspace** / **File → Open workspace** (nombre sugerido: `mambo9_alma_jwst`).
- Manual de referencia: https://carta.readthedocs.io/en/6.0/

### Cómo se usa CARTA en este proyecto (comprobado)
- **Image List → Matching**: la imagen 0 (NIRCam) es la referencia. En la imagen de ALMA se activa **XY** (alineación espacial). **No** se activa **R**, porque las unidades son distintas.
- **Contornos**: ícono de círculos concéntricos ◎ en la barra superior (no está en el menú *Widgets*). En **Data source** se elige la imagen de ALMA; luego **Generator**, **Generate** y **Apply**. Con XY activado, los contornos se dibujan también sobre NIRCam.
- Otros: **viewer mode** (un panel o varios), **File → Export image** (PNG), tecla **C** para dibujar regiones, **Widgets → Statistics Widget** para RMS y flujo en una región.

---

## 4. Datos

Ubicados en WSL, en `~/galaxias/`:

| Archivo | Tamaño | Qué es |
|---|---|---|
| `primer_cosmos_nircam_v0.7_f444w_30mas_sci.fits` | 4,3 GB | Mosaico JWST/NIRCam **F444W** (4,4 μm), PRIMER-COSMOS, 30 mas/píxel, unidades MJy/sr |
| `member.uid___A001_X3981_X2c9.Mosaic_7_sci.spw15_17_19_21.cont.I.pbcor.fits` | 12 MB | ALMA Banda 4, **solo continuo** (Stokes I), corregido por haz primario (`pbcor`). Jy/beam |

- **Importante:** el archivo de ALMA es **continuo** (cubo colapsado en frecuencia). Para buscar líneas de CO/[CI] como en el paper se necesitan los **cubos espectrales** de cada *spw*, que aún no están disponibles.
- Haz de ALMA: ~1,7″ × 1,4″.

---

## 5. Análisis realizado y hallazgos

### Contornos de ALMA (método mean-sigma-list)
- Media = 4,394 × 10⁻⁷ Jy/beam, **σ = 7,777 × 10⁻⁵ Jy/beam** (calculados por CARTA sobre toda la imagen).
- Lista de σ usada: −5, 5, 9, 13, 17, que da niveles −3,88e-4, 3,89e-4, 7,00e-4, 1,01e-3 y 1,32e-3 Jy/beam.
- Advertencias:
  - Al ser una imagen `pbcor`, el ruido crece hacia los bordes, así que el σ global probablemente está **sobreestimado**. Conviene medir el RMS en una región sin fuentes cerca del centro.
  - Sugerencia: usar niveles más bajos (−3, 3, 5, 7, 10, 15) y mostrar los negativos con línea punteada (pestaña Styling).

### Fuente 1: brillante en ALMA y "oscura" en NIRCam
- Posición aproximada: **RA 10:00:26.35, Dec +02:15:27.9** (ICRS).
- Pico en ALMA de ~1,4 × 10⁻³ Jy/beam, es decir, **S/N ≈ 18σ**. Fuente poco o nada resuelta (tamaño similar al haz), con una posible extensión o segunda componente hacia el sur.
- **Prácticamente sin contraparte en F444W** con la escala actual (lineal, 0–0,5 MJy/sr).
- Interpretación: candidata a **galaxia polvorienta con formación estelar intensa (DSFG)**, del tipo "NIR-dark".
- **Hipótesis sin verificar:** la posición coincide con la que se recuerda para **MAMBO-9** (Casey et al. 2019, z ≈ 5,85, dos componentes). **Confirmar en NED/SIMBAD o en el paper antes de afirmarlo.**

### Fuente 2: con contraparte en NIRCam
- Posición aproximada: **RA 10:00:23.46, Dec +02:15:36.9**.
- Fuente de ALMA compacta y brillante con una **galaxia clara en F444W** en el centro de los contornos. Sirve como caso de comparación.

### Próximos pasos del análisis
1. Ajustar la escala de NIRCam (por ejemplo 99,5 % con log o sqrt) para buscar una contraparte débil de la fuente 1.
2. Medir el RMS local y el flujo con regiones + Statistics Widget, o con Image fitting (gaussiana 2D).
3. Verificar la identificación de la fuente 1 (¿MAMBO-9?) en la literatura.
4. Conseguir los cubos espectrales de ALMA para buscar líneas.

---

## 6. Resumen del paper (Catán et al. 2026)

- **Problema:** los estudios de gas molecular preseleccionan galaxias brillantes en el óptico/IR cercano (por ejemplo PHIBSS), lo que deja fuera galaxias polvorientas, ineficientes o en transición. Los surveys ciegos de líneas (ASPECS) cubren áreas pequeñas.
- **Datos:** ALMA Banda 4 (MORA + Ex-MORA), **577 arcmin²** en COSMOS, resolución espectral de 16 MHz, sintonías centradas en 139,03 y 147,28 GHz.
- **Método:** usan el eje espectral de surveys diseñados para continuo.
  - Búsqueda **no sesgada** con LineSeeker (S/N ≥ 6, P_Pessimistic < 0,5): **18** detecciones.
  - Búsqueda **dirigida** con redshifts espectroscópicos (S/N ≥ 3,9, 1 % de contaminación): **36** líneas.
  - En total, **54 líneas en 52 galaxias**, de CO y [CI].
- **Por qué 0,5 < z < 5:** es el rango en que las líneas CO(2–1) … CO(7–6) y [CI] caen dentro de la Banda 4 (aprox. 131–151 GHz). La cobertura en z tiene huecos (por ejemplo z ≈ 0,76–1,29 y 1,64–2,05).
- **SED:** CIGALE con historia de formación estelar no paramétrica (7 bins), IMF de Chabrier, AGN identificados con VLA 3 GHz.
- **Masa de gas:** L′ → CO(1–0) con r_J1 (Boogaard et al. 2020) → α_CO dependiente de la metalicidad (Tacconi et al. 2018 + Sanders et al. 2021), con α_CO = 2,4–3,5. Para [CI] usan Heintz & Watson (2020).
- **Resultados:**
  - Mediana log M\* = 10,83 y log M_mol = 10,69.
  - 26 MS, 22 SB, 5 GV, 1 pasiva.
  - μ_gas aumenta con z en las galaxias activas.
  - Las GV muestran un pico de μ_gas en cosmic noon (posible feedback).
  - El protocúmulo en z ≈ 2,4 sesga los resultados hacia más gas; el COSMOS Wall (z ≈ 0,73) no.
  - Cinemática: 16 discos y 2 fusiones.
- **Limitaciones:** huecos en z, sesgo hacia galaxias ricas en gas, suposiciones encadenadas en la masa de gas, solo 5 GV, dependencia de la MS elegida, haz de ~1,5″.
- Solo 10 de las 52 galaxias de líneas se detectan también en el continuo a 2 mm (Long et al. 2026).

---

## 7. Comunicación con el profesor

- Se preparó un correo contando los avances: instalación de CARTA, matching, contornos con mean-sigma-list, las dos fuentes y la lectura del paper.
- Correcciones al borrador:
  - En las capturas, la fuente "oscura" es la **primera imagen** y la que tiene contraparte es la **segunda**. Revisar el orden de los adjuntos.
  - No mezclar "polvorienta" con "en transición": lo segundo requiere M\* y SFR.
  - Preguntar el enfoque en lugar de suponerlo.
- Preguntas pendientes para el profesor:
  1. ¿Tengo acceso a los **cubos espectrales** completos de Ex-MORA?
  2. ¿El trabajo se centrará en **continuo**, en **líneas** o en la **comparación ALMA–JWST**?
  3. ¿Qué herramienta usa el grupo para buscar líneas? (El paper usa LineSeeker.)

---

## 8. Conceptos clave ya explicados

Redshift y tiempo cósmico · main sequence y ΔMS (SB > +0,4; MS ±0,4; GV entre −1,3 y −0,4; pasiva < −1,3) · H₂ invisible → CO y [CI] como trazadores · escalera J y r_J1 · α_CO y metalicidad · μ_gas, SFE y t_dep · ajuste de SED · búsqueda no sesgada vs. dirigida · fidelidad · cosmic noon · feedback y quenching · sobredensidades y protocúmulos · haz, continuo vs. cubo y mapas de momentos.

Pregunta de autoevaluación que quedó abierta: *una galaxia green valley con μ_gas alto y SFR baja, ¿tiene t_dep largo o corto, y qué sugiere eso sobre por qué se apaga?*
