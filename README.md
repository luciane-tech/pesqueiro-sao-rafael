# Pesqueiro São Rafael — Sites

Dois sites estáticos (HTML puro, sem build):

| Pasta | O que é | Vercel → Root Directory |
|---|---|---|
| `pesqueiro-bio/` | Mini site para o link da bio do Instagram | `pesqueiro-bio` |
| `pesqueiro-sao-rafael/` | Site completo | `pesqueiro-sao-rafael` |

As fotos ficam em `fotos/` dentro de cada pasta (nomes em minúsculas, ex.: `logo.png`, `capa.jpg`, `link-pesca.jpg`).

## Publicar na Vercel
1. Em vercel.com → **Add New → Project** → importe este repositório.
2. Em **Root Directory**, escolha uma das pastas acima. Framework: **Other**. Sem comando de build.
3. **Deploy**. Repita para a outra pasta (dois projetos, mesmo repositório).

Cada `git push` atualiza os dois sites automaticamente.
