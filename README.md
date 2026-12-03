# StageVox Banks — Comunidad

Repositorio público de bancos de presets para [StageVox](https://github.com/Mangeloth/StageVox_App_Android).

## ¿Cómo aparece mi banco aquí?

Desde la app StageVox, abre **EXPLORAR BANCOS → COMUNIDAD → Compartir banco**. Tu banco se envía como una propuesta que el equipo revisa antes de publicar.

## Estructura

```
banks/
├── _indice.json          ← catálogo indexado (generado automáticamente)
├── f-*.json              ← bancos de referencia de fábrica
└── c-*.json              ← bancos de la comunidad
```

## Formato de banco

Cada archivo `.json` sigue el formato estándar de StageVox:

```json
{
  "fmt": "stagevox-bank",
  "v": 1,
  "meta": {
    "id": "c-nombre-autor-xxxx",
    "author": "NombreArtístico",
    "genre": ["rock", "pop"],
    "desc": "Descripción corta del banco",
    "date": "2026-12-03"
  },
  "bank": { ... }
}
```

## Para mantenedores

Los PRs de la comunidad se revisan manualmente. Al hacer merge, el GitHub Action regenera `_indice.json` automáticamente.
