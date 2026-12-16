# Historial de cambios

## [v1.2.0] — 2026-12-16

- Revisión narrativa y segunda lectura hasta `schr_177`, con 44 anomalías de fuente documentadas.
- Traducción de portada, menú y aviso de inicio, y nuevas composiciones gráficas.
- Corrección de glifos y compatibilidad estructural de los CPK.
- Instalador CLI con verificación de hashes, respaldo y restauración. Requiere CoZ limpio.
- Validación estática y restauración aislada verificadas. Consulta [las notas completas](docs/releases/v1.2.0.md).

## [v1.1.0] — 2026-09-25

- Nueve recursos gráficos de interfaz traducidos al español: configuración, biblioteca, música, accesos rápidos, TIPS, álbum y backlog. La traducción narrativa de `v1.0.0` permanece intacta.
- El instalador aplica los gráficos a `languagebarrier/c0data.cpk` de CoZ 1.1.3 mediante un delta verificado. Los CPK originales `system_eng.cpk` y `manual_eng.cpk` no se modifican.
- Actualización directa desde `v1.0.0` conservando su backup histórico; instalación limpia, reinstalación y restauración verificadas.
- El instalador termina sin iniciar el juego ni el launcher de CoZ. Puede tardar más al procesar `c0data.cpk` (aproximadamente 2,26 GB).
- Tres capturas nuevas de la interfaz en español en la portada del repositorio.

## [v1.0.0] — 2026-09-25

- Primera versión pública de la traducción completa al español de CHAOS;HEAD NOAH.
- Texto revisado editorialmente en contexto, terminología, voces y registro.
- Compatibilidad exacta con CHAOS;HEAD NOAH para Steam y Committee of Zero Overhaul Patch 1.1.3 (`intVersion: 8`).
- Instalador gráfico con detección, validación, copia de seguridad, verificación y restauración.
- Prueba manual dentro del juego completada. Se podrán publicar correcciones puntuales en versiones posteriores.
