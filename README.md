# Rádio — ondas e player

Duas páginas estáticas, sem dependências externas e sem build.

| Ficheiro | O que é |
| --- | --- |
| `index.html` | Entrada, com ligações para as duas páginas |
| `ondasderadio.html` | Visualizador de ondas de rádio (antena + frentes de onda + traço do sinal) |
| `radio.html` | Player de áudio: ficheiro local ou URL de stream, espectro em tempo real |
| `vercel.json` | `cleanUrls` (ex.: `/radio` em vez de `/radio.html`) |

## Local

Abrir `index.html` no browser, ou servir a pasta:

```powershell
cd "C:\Users\JCPereira\Desktop\Filipe Pereira\radio"
python -m http.server 5500   # ou: npx serve .
```

Abrir em <http://localhost:5500>.

## Publicação

Já ligado ao GitHub e à Vercel: **cada push para `main` faz deploy automático**.

```powershell
git add -A
git commit -m "..."
git push
```

Deploy manual (CLI instalada globalmente, não precisa de `npx`):

```powershell
vercel deploy --prod
```

- Produção: <https://radio-five-henna.vercel.app>
- Repositório: <https://github.com/filipepereira411/radio-ondas>
- Projeto Vercel: `flda-2/radio`

## Notas

- `radio.html` precisa de um gesto do utilizador para arrancar o `AudioContext` (política dos browsers).
- Streams de outros domínios tocam, mas o espectro só anima se o servidor enviar `Access-Control-Allow-Origin`.
- As páginas não usam scripts inline bloqueados por CSP porque são servidas como estáticas na Vercel, sem cabeçalho CSP próprio.
