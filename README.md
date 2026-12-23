# Site simplificandocomplexidades.com.br

Site estático de uma página (index.html + img/), hospedado no GitHub Pages.

## Arquivos
- `index.html`: o site inteiro. Os livros e a errata ficam em listas no script, no fim do arquivo.
- `img/`: capas, favicon e imagem de prévia para redes sociais (og.jpg).
- `CNAME`: diz ao GitHub Pages qual é o domínio.
- `.nojekyll`: publica os arquivos como estão.

## Como registrar uma correção (errata)
No fim do `index.html`, procure `const errata = [` e acrescente uma linha por correção:

    {livro:'estatistica', pag:'42', onde:'Exemplo 3.2, linha 4', le:'texto errado', leia:'texto certo', data:'jan/2027'},

`livro` pode ser `estatistica`, `matematica` ou `aprendizagem`. Apague a linha de exemplo antes da primeira correção real.

## Como pôr um link de compra
Na lista `const books = [`, troque `['Amazon','']` por `['Amazon','https://...']`. O botão fica ativo sozinho.

## DNS no registro.br
Em registro.br > Domínios > simplificandocomplexidades.com.br > DNS > "Editar zona" (usando os servidores DNS do Registro.br), crie:

| Tipo  | Nome | Valor |
|-------|------|-------|
| A     | (vazio) | 185.199.108.153 |
| A     | (vazio) | 185.199.109.153 |
| A     | (vazio) | 185.199.110.153 |
| A     | (vazio) | 185.199.111.153 |
| CNAME | www  | anthonylins.github.io |

A propagação leva de minutos a algumas horas. Depois, em Settings > Pages do repositório, marque "Enforce HTTPS".

## Versão em inglês
`en/index.html` é o site em inglês (mesmo visual; imagens em `../img/`). A errata em inglês fica na lista `errata` desse arquivo, com `livro:'statistics'` ou `'math-ai'`. Ao mudar textos em português, lembre de ajustar o inglês também.

## Google
`sitemap.xml` (páginas PT e EN, com hreflang) e `robots.txt` (aponta para o sitemap). Cada página tem descrição e dados estruturados do livro (JSON-LD). Ao incluir um livro novo, atualize o `lastmod` do sitemap e o JSON-LD.
