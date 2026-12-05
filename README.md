# Linha do Tempo: governe a humanidade

Jogo de cartas no estilo "arraste para a esquerda ou para a direita". Você decide o destino de uma sociedade, da invenção da agricultura até a era da inteligência artificial.

As situações são apresentadas sem nomes e sem contexto óbvio. Só depois da escolha o jogo revela o que ela significou na história ("Você crucificou Jesus", "Você nomeou Hitler", "Você assinou o Protocolo de Montreal"). A ideia é mostrar que as escolhas que hoje parecem óbvias não eram nada claras na hora.

## Como jogar

- Arraste a carta, use as setas do teclado (← →) ou clique nos botões.
- Cinco indicadores: Povo, Riqueza, Ordem, Saber e Planeta. Se qualquer um chegar a 0 ou a 100, a sociedade colapsa.
- Ao fim das 23 cartas, se os cinco ficarem entre 25 e 75, você alcançou uma sociedade autossustentável.

## Rodar localmente

Abra o `index.html` no navegador. Não há dependências.

## Publicar no GitHub Pages

1. Crie um repositório e envie `index.html` e este `README.md`.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O jogo ficará em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Adicionar cartas

No `index.html`, edite o array `C`. Cada carta tem este formato:

```js
['Era', 'Ano', '🎴', 'Situação sem revelar o evento.',
 ['Rótulo esquerdo', [povo, riqueza, ordem, saber, planeta], 'Você ... (resultado histórico).'],
 ['Rótulo direito',  [povo, riqueza, ordem, saber, planeta], 'Você ... (resultado histórico).']]
```
