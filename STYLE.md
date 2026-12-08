# Como cada conceito é explicado

O padrão é o do meu cheat sheet original (`git show c12a85a:JS-CheatSheet.js`).
As explicações ficam em português de Portugal, com palavras do dia a dia. Os termos técnicos e o código ficam em inglês: loop, array, function, key, index, stack, queue, row, col. Uma ideia por bloco.

## Forma de cada bloco

```js
//--------------------------------------------------------------------
// nome() - // serve para <uma situação concreta, em palavras simples>.

<código mínimo com dados reais: "Tiago", "Adelia", 1987>
expressao; // result ==> valor
// nota: <o que acontece se fizer diferente, ou a armadilha>
// nota2: <só se fizer mesmo falta>
```

## Regras

- A primeira linha é sempre `// nome - // serve para …`. Não há mais títulos.
- Não há secções com etiqueta, como "Para que serve", "Regra essencial", "Confusão possível", "Pergunta" ou "Resposta".
- O exemplo usa dados reais e pequenos. Primeiro o código, depois o resultado.
- Cada `// result ==> valor` é verdadeiro e verificado por `node check-results.js`.
- Estado depois de cada passo: a seguir a cada linha que muda uma variável (`set`, `push`, `pop`, `delete`, `=`, `++`, `sort`…), uma linha `// nomeDaVariavel ==> valor` com o valor completo nesse momento. Não presumo que se adivinha o que mudou. Um Map escreve-se como objeto (`// balances ==> { ana: 10 }`) e um Set como array. `node check-results.js` verifica estas linhas. Nunca as ponho dentro de loops ou funções: aí uso o traço `/* */`.
- Propriedades como `size` ou `length` levam sempre a explicação do que contam: `// size = quantas keys; não olha para os values`.
- Loops e `console.log`: mostra o que aparece no ecrã, linha a linha, num `/* */` a seguir a `// result ==>`.
- Sintaxe nova: escreve os nomes das partes por cima do código, como fiz no for:
  ```js
  //      PARTIDA     CHEGADA          INCREMENTO
  // for (let i = 0; i < lista.length; i++) { … }
  ```
- No máximo duas notas (`// nota:` e `// nota2:`). Uma nota diz o que acontece se fizer de outra maneira.
- Usa primeiro a palavra simples e depois o termo técnico: "o nome sobe, o valor não — chama-se hoisting".
- Para comparar casos parecidos, usa dois exemplos lado a lado com o resultado de cada um. Não uses tabelas.
- Sem frases de manual. Se uma linha não ajuda a prever o resultado, sai.

## Exemplo de referência

```js
//--------------------------------------------------------------------
// break com label - // serve para sair dos dois loops de uma vez, quando já encontrei o que procurava.
{
  const grid = [
    [1, 2],
    [3, 4],
    [5, 6],
  ];
  const seen = [];
  search: for (let row = 0; row < grid.length; row++) {
    for (let col = 0; col < grid[row].length; col++) {
      seen.push(`row ${row}, col ${col} => ${grid[row][col]}`);
      if (grid[row][col] === 4) break search;
    }
  }
  seen.length; // result ==> 4
  /* row 0, col 0 => 1
     row 0, col 1 => 2
     row 1, col 0 => 3
     row 1, col 1 => 4     <- parou aqui, o 5 e o 6 nunca aparecem */
  grid[1][0]; // result ==> 3
}
// nota: com "break" sem label, só sai o loop de dentro e o de fora continua, por isso aparecem o 5 e o 6.
// nota2: grid[1][0] → primeiro a row, depois a col.
```

## Algoritmos: construir por camadas

Para um algoritmo, faço como no vídeo da LC 200: o código vai crescendo, uma camada de cada vez.

- O passo 1 é o esqueleto: a função, o contador, o ciclo principal, a chamada a uma função auxiliar com nome e o `return`.
- Cada passo seguinte preenche uma parte. Marco no código onde cada parte entra, com `// passo 2 — …`, `// passo 3 — …`.
- Cada caso tem o seu `if` explícito, com um comentário simples por cima: `// cima`, `// baixo`, `// esquerda`, `// direita`. Repetir código é aceitável.
- Uso nomes completos (`row`, `col`, `count`, `seen`) e escrevo sempre os limites (`row > 0`).
- Não uso truques no código de estudo: arrays de direções com `dr/dc`, `?.` para fugir aos limites, `head++` em vez de `shift()`, `continue`, várias instruções numa linha.
- A otimização fica numa nota no fim: `// nota: shift() é O(n); com um índice fica O(1).`
