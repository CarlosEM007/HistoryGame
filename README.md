# Chrono Quest

![Unity 6](https://img.shields.io/badge/Unity-6-222c37?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Jogo educativo](https://img.shields.io/badge/jogo-educativo-1e88e5)
![Status](https://img.shields.io/badge/status-concluído-2e7d32)

> Um jogo educativo em pixel art sobre a Pré-História, e o meu primeiro jogo completo na Unity.

**[▶ Jogar no Unity Play](https://play.unity.com/en/games/85eda6ff-cd9a-4e66-9f95-b1ce26dbbe09/chrono-quest)**

![Tela inicial do Chrono Quest, com o título sobre um castelo em pixel art](docs/images/menu.webp)

## Sumário

- [Sobre o jogo](#sobre-o-jogo)
- [Como jogar](#como-jogar)
- [Capturas de tela](#capturas-de-tela)
- [Como foi o projeto](#como-foi-o-projeto)
- [Histórico de commits](#histórico-de-commits)
- [Tecnologias](#tecnologias)
- [Estrutura do código](#estrutura-do-código)
- [Sobre este repositório](#sobre-este-repositório)
- [Créditos](#créditos)
- [Autor](#autor)

## Sobre o jogo

O Chrono Quest foi o trabalho da disciplina de **Desenvolvimento de Jogos** da faculdade. O objetivo era criar um **jogo educativo para apresentar em uma escola**. O projeto durou seis meses, foi feito em um grupo de três pessoas, e eu fiquei responsável pela programação.

A ideia original era viajar no tempo por várias eras e aprender sobre cada uma delas. Para entregar no prazo, o jogo ficou em uma era só: a **Pré-História**. Os itens coletáveis ainda trazem curiosidades de várias épocas.

- Exploração de um mapa 2D visto de cima
- Livro com páginas que explicam o que o jogador encontra
- Itens coletáveis em caixas quebráveis, cada um com um texto sobre sua época
- Quebra-cabeça de quadros que abre uma passagem secreta atrás de uma estante
- Minijogo para acender uma tocha com pano, gordura, pederneira e sílex: uma barra de acerto define a força da faísca
- Caverna com inimigos, ataque corpo a corpo e três corações de vida
- Detalhes escondidos, como pássaros que voam quando o jogador se aproxima e um chefe secreto

## Como jogar

| Ação | Controle |
| --- | --- |
| Andar | `W` `A` `S` `D` ou setas |
| Atacar | `Espaço` ou clique esquerdo |
| Interagir | `E` |
| Fechar janela | `Esc` |
| Virar página do livro | `←` `→` |

## Capturas de tela

| Vila | Minijogo da tocha |
| --- | --- |
| ![Personagem em uma vila com casas de madeira, árvores e pássaros](docs/images/vila.png) | ![Mesa com pano, osso e pote de gordura para montar a tocha](docs/images/tocha.png) |

![Tela de itens encontrados, com a descrição da pedra lascada](docs/images/itens.png)

## Como foi o projeto

Comecei este jogo **sem saber fazer quase nada na Unity**. Scripts bem organizados, animações, interações, combate e controle de cenas: aprendi tudo durante o projeto. Muita coisa ficou improvisada, mas funcionando, e foi aqui que comecei a entender como um jogo funciona por dentro.

**Desafios**

- **Escopo:** o jogo começou com coleta de recursos, bancada e construção, num estilo parecido com Age of Empires, passando por várias eras. Era grande demais para o prazo, então essa parte foi cortada e o jogo ficou em uma era.
- **Minijogo da tocha:** levei duas semanas para fazer, e ficou entre as partes que mais gosto.
- **Prazo e volume de trabalho:** conforme a entrega se aproximava, a pressão aumentava, e dá para ver isso nos commits.

**Aprendizados**

- A base de tudo que fiz depois na Unity: organização de scripts, animação, colisão, interface e cenas.
- Cortar escopo cedo é melhor do que tentar fazer tudo.
- Gostei tanto de fazer que fui adicionando detalhes só pela diversão, como os pássaros e o chefe secreto.

Também desenhei parte da arte: cerca de 10% do cenário e alguns objetos específicos para os quais não encontrei um sprite bom.

Todo o código foi escrito por mim, **sem uso de IA**.

**Resultado:** tirei **nota máxima**, e o jogo foi muito elogiado pela turma.

## Histórico de commits

Os primeiros commits são bem descritivos, como "Criado sistema de coleta de itens, faltam alguns detalhes mais estéticos". Com o prazo chegando, fui mexendo em tanta coisa ao mesmo tempo que já não lembrava o que tinha feito, e o último commit virou:

```text
feat: Coisa pa porra
```

Deixei o histórico como está, porque ele faz parte da minha história. Hoje faço commits menores e com mensagens claras.

## Tecnologias

- **Unity 6** (6000.2.2f1)
- **C#**
- **Física 2D e Tilemap**
- **TextMeshPro**
- **Aseprite**, para parte dos sprites

## Estrutura do código

```text
Assets
├── Animations   # Animações do jogador, inimigos e livro
├── Prefabs      # Jogador, inimigos, vegetação, construções e teleporte
├── Scenes       # Cena do jogo
├── Scripts      # Código do jogo
│   ├── Model    # ScriptableObjects (páginas do livro, quadros) e enums
│   └── Puzzles  # Quebra-cabeça dos quadros
├── Sprites      # Arte do jogo
└── Tilemap      # Mapas
```

Alguns pontos do código:

- **`LivroScript` e `Pagina`:** cada página do livro é um `ScriptableObject`, então novas páginas são criadas pelo editor, sem mexer no código.
- **`TochaScript` e `TochaBarScript`:** o minijogo da tocha, com ingredientes arrastáveis e uma barra de acerto. Onde a seta para define a força da faísca (`FaiscaForca`: fraca, média ou forte).
- **`InimigoScript`:** o inimigo detecta o jogador por área de visão e só o persegue se tiver linha de visão (`OverlapCircle` + `Raycast`).
- **`PuzzleOne` e `MolduraScript`:** o jogador carrega as molduras até os quadros certos, e a estante se move quando a combinação está correta.
- **`HudGambiarra.cs`:** o nome diz tudo. Fica aqui como registro honesto de um primeiro projeto.

## Sobre este repositório

Este repositório serve **apenas para consultar o código-fonte**. A pasta `Packages` não está versionada, então o projeto **não abre diretamente na Unity**. Para jogar, use o [link do Unity Play](https://play.unity.com/en/games/85eda6ff-cd9a-4e66-9f95-b1ce26dbbe09/chrono-quest).

## Créditos

- **Fonte:** Thaleah Pixel Font
- **Música do chefe secreto:** trilha de Dark Souls
- **Sprites e tileset:** parte feita por mim e parte de pacotes de terceiros

> Vou procurar os assets que usei.

## Autor

**Carlos Eduardo Menegassi**: programação

[GitHub](https://github.com/CarlosEM007) · [LinkedIn](https://www.linkedin.com/in/carlosemenegassi/)
