# Pesqueiro São Rafael — Sites

Dois sites estáticos (HTML puro, sem build), publicados num único projeto da Vercel:

| Endereço | Pasta | O que é |
|---|---|---|
| https://pesqueiro-sao-rafael.vercel.app/ | `pesqueiro-sao-rafael/` | Site completo |
| https://pesqueiro-sao-rafael.vercel.app/bio/ | `pesqueiro-bio/` | Mini site para o link da bio do Instagram |

O `vercel.json` na raiz faz essa ligação. Na Vercel, o **Root Directory** deve ficar vazio (raiz do repositório).

As fotos ficam em `fotos/` dentro de cada pasta (nomes em minúsculas, ex.: `logo.png`, `capa.jpg`, `link-pesca.jpg`).

Cada `git push` na branch `main` atualiza os dois sites automaticamente.
