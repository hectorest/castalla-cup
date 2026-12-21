# Castalla Cup · Cena de Navidad CF Castalla Juvenil

App para la cena de equipo con torneo de FIFA 21: inscripción (pizza o kebab), draft en directo con pantalla para la TV y el móvil, liga única tipo Champions con parejas rotativas, clasificación y reglamento.

- Web estática servida con GitHub Pages.
- Datos en Supabase (tabla `docs`, tiempo real). Las acciones de organizador piden un PIN que se comprueba en el servidor.
- `players.json`: jugadores y clubes de FIFA 21 (datos públicos de sofifa, media 67+).
- `players_fc26.json`: jugadores y clubes de EA FC 26 (datos públicos de sofifa, actualización del 19/09/2025, media 67+).
- `players_fc27.json`: jugadores y clubes de EA FC 27 (medias oficiales de lanzamiento, 12/09/2026, vía Kaggle «EA SPORTS FC 27 Player Ratings»; fútbol masculino, media 67+).
- El juego se elige en Organizar → Juego.
- `vendor/supabase.js`: supabase-js 2.120.1 (UMD).
