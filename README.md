# AP-12 · Entrenador de Oído Absoluto en Piano

Aplicación web autocontenida (`index.html`, sin dependencias externas ni archivos MP3) diseñada para el entrenamiento real de **oído absoluto (Absolute Pitch)** en piano mediante **Web Audio API** y **Web MIDI API**.

**Demo en vivo:** [https://roicortegoso.github.io/absolute-pitch/](https://roicortegoso.github.io/absolute-pitch/)

## Características principales

- **Motor Acústico Web Audio API (`La4 = 440.00 Hz` 12-TET):**
  - *Piano Acústico*: Síntesis aditiva con inarmonicidad real de cuerda rígida, tricordio estéreo ligeramente desafinado, transitorio de fieltro/martillo, resonancia de tabla armónica y reverb algorítmica de sala.
  - *Piano Eléctrico*: Timbre tipo Rhodes con campana armónica (*tine*) y chorus estéreo.
  - *Onda Pura*: Senoide de referencia sin pistas tímbricas para aislar el reconocimiento puro de clase de altura (*chroma*).
- **Pedagogía Anti-Relativa:**
  - **Ear Wash**: Barrido suave de ruido rosa filtrado + microtonos no diatónicos entre preguntas para borrar la memoria ecoica tonal de la nota anterior.
  - **Saltos de octava obligatorios**: Rango configurable de `C2` a `C6` (por defecto `C3–C5`) forzando cambios de tesitura.
  - **Cronómetro de reacción en milisegundos**: Distingue respuestas instintivas (`< 1500 ms`) del cálculo relativo lento.
- **3 Modos de Entrenamiento:**
  1. **Progresivo (Por capas)**: Inicia con 3 notas ancla dispersas (`Do`, `Fa#`, `La`) y desbloquea automáticamente la siguiente al superar el `85%` de acierto en `15` intentos.
  2. **Libre / Personalizado**: Selección manual de cualquiera de las 12 notas cromáticas y presets rápidos.
  3. **Polifónico (Avanzado)**: Identificación de 2 o 3 notas simultáneas sin contexto cadencial, con opción de arpegiar en la revisión.
- **Controles de Estudio:**
  - Teclado interactivo de 1 octava con notación Latina (`Do-Re-Mi`), Anglosajona (`C-D-E`) u Oculta.
  - Atajos ergonómicos (`A-S-D-F-G-H-J` blancas, `W-E-T-Y-U` negras, `Espacio` repetir, `Enter` siguiente).
  - Soporte **Web MIDI API** *plug-and-play* para responder desde cualquier piano digital o controlador USB.
- **Analíticas y Repetición Espaciada Adaptativa (`localStorage`):**
  - Prioriza dinámicamente las notas con mayor tasa de error o mayor latencia de respuesta.
  - Mapa de calor de dominio de las 12 notas cromáticas y matriz de confusión `12×12` con detección automática de sesgos por semitono.
