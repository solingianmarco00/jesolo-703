# Jesolo 70.3

Webapp del piano di allenamento di 18 settimane per l'IRONMAN 70.3 di Jesolo, sabato 24 aprile 2027.

- `index.html`: la webapp, senza dipendenze.  A ogni modifica va aumentato `VER` in fondo al file: le app aperte si aggiornano da sole.
- `piano.json`: il piano, una riga per seduta. Si aggiorna ogni sera dopo le 21.

Per provarla in locale: `python3 -m http.server`, poi apri `http://localhost:8000`.
