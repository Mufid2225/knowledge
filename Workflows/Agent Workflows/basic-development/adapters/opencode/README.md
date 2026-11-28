# Adapter OpenCode — basic-development

Adapter ini menerjemahkan role universal `basic-development` ke struktur
`.opencode/` OpenCode. Salin folder `agents/` dan `commands/` ke root project,
lalu sesuaikan bagian project-specific berdasarkan manifest dan dokumentasi
project tersebut.

## Cara Pakai

Instruksikan AI agent di project untuk membaca:

```text
Workflows/Agent Workflows/basic-development
```

AI agent boleh menyalin adapter ini ke `.opencode/`, tetapi harus membuat
project adapter terlebih dahulu dan tidak boleh menyalin command verification
secara buta.

## Mapping

| Universal role | OpenCode agent |
|---|---|
| Analyst | `analyst` |
| Planner | `planner` |
| Builder | `builder` |
| Reviewer | `reviewer` |
| Verifier | `verifier` |

## Catatan

File adapter ini sengaja tidak berisi provider, API key, secret, atau command
stack-specific. Permission OpenCode harus diperiksa kembali setelah disalin.
