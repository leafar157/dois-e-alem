# Regras do repositório dois-e-alem (site doisealem.com.br)

Leia antes de qualquer tarefa. Vale para qualquer agente de IA (Codex, ChatGPT, Claude) e para quem editar à mão.

## O que é
Site estático publicado pelo GitHub Pages a partir do ramo `main`, pasta raiz. Domínio: doisealem.com.br. Sem build, sem framework: HTML, CSS e JavaScript puros. Textos em português do Brasil.

## Quem cuida de cada parte
- `ofertas/`: página-ponte do canal de ofertas no Telegram (@doisealemofertas). É o destino dos anúncios pagos e do link da bio do Instagram. Quem cuida é o Claude (projeto Dois e Além Ofertas). **Não alterar, mover, renomear nem apagar nada dentro de `ofertas/`.**
- `CNAME`: liga o domínio doisealem.com.br a este site. **Não alterar nem apagar.**
- `img/logo-512.jpg` e `img/logo-192.jpg`: usados pela página de ofertas. Não sobrescrever. Para outras imagens, criar arquivos novos com outro nome.
- `index.html` da raiz e pastas novas (por exemplo `canal/` ou `vlog/`): livres para o site da marca e do canal do casal (Rafael e Keila).

## Regras que não podem quebrar
1. Os endereços `doisealem.com.br/ofertas` e `doisealem.com.br/ofertas/?o=...` precisam continuar abrindo a página de ofertas.
2. Hoje a raiz só redireciona para `ofertas/`. Se a raiz virar a página da marca:
   - quem chegar na raiz com `?o=` na URL continua sendo mandado para `ofertas/` com o mesmo `?o=`;
   - a página nova da raiz tem um link visível para `ofertas/`.
3. Sem cookies e sem script, pixel ou fonte de terceiros, a não ser que o Rafael peça na tarefa.
4. Testar no tamanho de celular (uns 390 px de largura) antes de entregar.

## Como entregar
- Agentes que não sejam o Claude entregam sempre por pull request, nunca com push direto no `main`. O Rafael revisa a aba "Files changed" e aprova.
- O Claude faz push direto no `main` só dentro de `ofertas/` e `img/`, e sempre puxa o `main` antes de mudar qualquer coisa.

## Code Review Rules
- Pull request que altera qualquer arquivo em `ofertas/` ou o arquivo `CNAME` não deve ser aprovado: avisar no review.
- Pull request que muda o `index.html` da raiz precisa manter as regras 1 e 2 acima: conferir no review.
