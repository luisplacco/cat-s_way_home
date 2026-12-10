# Cat's Way Home

Joguinho de perguntas em inglês feito para uma aula de inglês. Cada resposta certa leva o gatinho um passo mais perto de casa.

## Como se joga

- Aparece uma frase com uma lacuna, por exemplo: *I have lived here ____ 2010.*
- Você escolhe a palavra que completa a frase: **since**, **for**, **already**, **just** ou **yet**.
- Acertou, o gatinho anda. Com 9 acertos ele chega em casa, com direito a confete e música.
- Errou 4 vezes, o gatinho se perde e o jogo acaba.

São 14 frases, sorteadas em ordem diferente a cada partida.

## Como rodar

Não precisa instalar nada. Baixe o repositório e abra o arquivo `index.html` no navegador.

```bash
git clone https://github.com/luisplacco/cat-s_way_home.git
```

O jogo foi feito para tela de computador e tem som: a música de fundo começa junto com a página.

## Tecnologias

- HTML, CSS e JavaScript puro
- [canvas-confetti](https://github.com/catdad/canvas-confetti) para o confete da vitória

## Estrutura

```
index.html   a página do jogo
script.js    as perguntas e a lógica (acertos, erros, movimento do gato)
styles.css   o visual
midias/      imagens e sons
```
