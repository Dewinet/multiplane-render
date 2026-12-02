# multiplane-render

Runner render untuk video penjelas 2.5D. Repo ini hanya berisi workflow; konten dan mesin berada di repo privat.

- `voice` — membuat narasi (1 permintaan TTS per episode) lalu menyelaraskan waktu kata.
- `render` — merender episode secara paralel (≤20 runner) lalu merakit video dan audio.

Kedua workflow hanya dijalankan manual (`workflow_dispatch`) dan membutuhkan secret `STUDIO_TOKEN` serta `GEMINI_API_KEY`.
