# Desafio AVL: A Jornada do Equilíbrio

Jogo de tabuleiro para quatro jogadores aprenderem **Árvores AVL**, direto no navegador.

**[Jogar em português](https://mariaclarasantossilva.github.io/Portfolio/projetos/desafio-avl.html)** · **[Play in English](https://mariaclarasantossilva.github.io/Portfolio/projetos/desafio-avl-en.html)**

![Tabuleiro do Desafio AVL com 30 casas, quatro peões, dado e classificação](docs/tabuleiro.png)

## Do que se trata

Rotações e fatores de balanceamento são abstratos no papel. O jogo transforma esse estudo em uma corrida com perguntas, cartas e um chefão. O projeto está em desenvolvimento.

## Como jogar

1. Quatro jogadores usam o mesmo computador, cada um com um peão de cor diferente.
2. Na sua vez, lance o dado e cumpra o que a casa pede: pergunta, sorte, azar, carta surpresa, rotação, bônus e outras.
3. Quem erra uma pergunta volta 1 casa.
4. Na casa 30 está o Guardião do Equilíbrio, com cinco etapas sobre uma AVL montada na hora.
5. Vence quem chegar primeiro e acertar as cinco etapas. No Guardião, errar só repete a etapa.

A dificuldade sobe ao longo do caminho:

| Região | Casas | Nível das perguntas |
| --- | --- | --- |
| Floresta dos Nós | 1 a 7 | Fácil |
| Caminho do Equilíbrio | 8 a 14 | Intermediário |
| Montanha das Rotações | 15 a 21 | Difícil |
| Castelo AVL | 22 em diante | Muito difícil |

## O que tem dentro

- 64 perguntas em quatro níveis de dificuldade, com dica e explicação
- Tabuleiro de 30 casas desenhado em SVG
- Inserção e rotações AVL (LL, RR, LR e RL) implementadas no código, usadas para gerar e corrigir as etapas do Guardião
- Partida salva automaticamente no navegador (`localStorage`)

## Como executar

Não precisa instalar nada. Baixe o repositório e abra `index.html` no navegador.

```bash
git clone https://github.com/MariaClaraSantosSilva/Desafio-AVL.git
```

## Estrutura

| Arquivo | Conteúdo |
| --- | --- |
| `index.html` | Jogo completo em português |
| `en.html` | Versão em inglês |
| `docs/tabuleiro.png` | Imagem do tabuleiro |

Cada versão do jogo é um único arquivo com HTML, CSS e JavaScript, sem bibliotecas externas.

## Autoria

[Maria Clara Santos da Silva](https://github.com/MariaClaraSantosSilva)
