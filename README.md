# projeto_matera

Painel do **Desafio 08 – FHEMIG: Banco de Leite Humano** (Chamada FAPEMIG‑SEDE 018/2026 – HubMG GOV), publicado como site estático no GitHub Pages.

## Conteúdo

| Caminho | O que é |
|---|---|
| `index.html` | O painel (página única, sem build) |
| `data/links.json` | Índice das referências citadas no painel |
| `docs/<documento>/` | Páginas dos documentos renderizadas (`s*.jpg`) e camada de texto (`t.json`) usadas pelo leitor embutido |
| `orig/` | PDFs originais: edital, anexos I–IX, normas técnicas rBLH, RDC 918/2024, manual Anvisa, rBLH em Dados 2025 |
| `img/` | Fotos da galeria (BLH Maternidade Odete Valadares / HMIPV Porto Alegre / Anvisa / rBLH) |

## Publicação

Settings → Pages → *Build and deployment* → Source: **Deploy from a branch**, branch `main`, pasta `/ (root)`.
O site fica em `https://matheusmarcondes1.github.io/projeto_matera/`.

## Observações

- Fora do Claude, o plano/cronograma editável do painel salva só no navegador de quem usa (`localStorage`); não há sincronização entre pessoas.
- O repositório é público: tudo aqui (inclusive os PDFs) fica acessível a qualquer pessoa.
