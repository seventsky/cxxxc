# Site da Cosima Lynn Vaughn

Site estático (HTML, CSS e JS puros, sem build) que apresenta a Cosima Lynn Vaughn, personagem original de roleplay no universo de Percy Jackson. O link vai no perfil de RP da autora. Escreva em português do Brasil.

## Arquivos

- `index.html`: versão 2 (página de série). A versão 1 está em `v1.html`.
- `v1.html`: versão 1, que já funciona. É uma página de rolagem em "descida", da praia até a caverna, e a tela escurece conforme desce. **É a fonte do texto: os capítulos vêm daqui e não se reescreve nada.**
- `referencia-layout.jpg`: referência visual da versão 2.
- `assets/`:
  - `fundo-1-praia.jpg`, `fundo-2-ondas.jpg`, `fundo-3-mata.jpg`, `fundo-4-agua-luz.jpg`, `fundo-5-mar-profundo.jpg`, `fundo-6-caverna.jpg`: fundos, todos com mais ou menos 736 px de largura. Escureça, desfoque de leve e coloque granulado para disfarçar a baixa resolução.
  - `retrato-cosima.jpg`: foto original da Cosima (face claim).
  - `cosima-recorte.png`: a mesma foto com o fundo removido, em PNG transparente. Use na figura que sai da moldura.
  - `retrato-evangeline.jpg`: face claim da Evangeline.
  - `cena-sonho.jpg`: cena do tridente debaixo d'água, usada no episódio do sonho.
  - `diario/`: capa, papel, fita adesiva e objetos colados no diário (as sombras já vêm nas imagens).
  - `inventario/`: fotos dos itens do inventário, com o fundo original.

## Tarefa: versão 2

Refazer o site no formato de página de série de streaming, como em `referencia-layout.jpg`:

- **Card principal:** cantos arredondados. A metade esquerda tem a imagem do episódio atual, dessaturada, e a direita é um painel escuro.
- **Figura:** `cosima-recorte.png` grande, no centro, estourando a borda de cima do card.
- **Círculos:** linhas finas e concêntricas atrás da figura, como na referência. Elas lembram a moeda do óbolo.
- **Título:** "COSIMA" em Cinzel 900 (Google Fonts), pontuda e em caixa alta. Os números e os outros títulos usam a mesma fonte. Embaixo vai uma sinopse curta.
- **Episódio atual:** no rodapé do card, o número grande (01), o nome do episódio e uma seta para o próximo.
- **Play:** botão circular preto saindo pela borda esquerda do card. Ele abre o leitor do episódio.
- **Canto superior esquerdo:** a marca do óbolo, que já existe em SVG no `index.html`.
- **Canto superior direito:** só o botão de menu, que abre a ficha da personagem (sem selos "OC" e "RP").
- **Lista de episódios:** fica à direita, com número, título, tempo de leitura e uma miniatura que sai um pouco da borda direita do card, como na referência. Clicar num episódio abre a história dele no leitor (e o card atrás troca a imagem, a sinopse e o número).
- **Leitor:** abre por cima do card, escuro, com o texto completo do capítulo e o botão "próximo episódio" no fim. Os efeitos abaixo acontecem dentro dele.
- **Fundo:** paleta azul: marinho quase preto, cobalto e osso (tirada das imagens de referência da autora), com granulado. As fotos mantêm as cores delas.
- **Celular primeiro (390 px):** o card fica vertical (figura, título, sinopse e play), e a lista de episódios fica embaixo.

### Episódios

| # | Título | Fundo | Miniatura | Sinopse |
|---|---|---|---|---|
| 01 | Antes dela | praia | praia | A filha de Thanatos, um deus do mar e uma marca deixada no parto. |
| 02 | A praia | ondas | ondas | Uma casa que não a queria e um mar que respondeu. |
| 03 | Meio-sangue | mata | mata | Dias vagando, até um garoto de olhos dourados reconhecer o que ela era. |
| 04 | Gente | água com luz | água com luz | Tifão, o Velocino de Ouro e o preço de buscá-lo. |
| 05 | Do outro lado | mar profundo | mar profundo | Cronos, a revolução e um olho a menos. |
| 06 | As perdas | mar profundo | retrato-evangeline | Evangeline voltou, mas não inteira. |
| 07 | O sonho | cena-sonho | cena-sonho | Poseidon numa poltrona no meio da água, e o presente de Circe. |
| 08 | O que sobrou | mar profundo | mar profundo | Sem os poderes do pai, sem a magia de Circe. |
| 09 | Hoje | caverna | caverna | Uma caverna perto do mar e a mesma ambição. |

Sinopse da série, que aparece antes de escolher um episódio: "Filha de Poseidon, neta de Thanatos. Herdeira do mar e da morte."

### Efeitos que precisam continuar (já estão implementados no index.html)

- **Marca do óbolo:** queima em vermelho e pulsa nos episódios 02, 05 e 06.
- **Frases que sobem como bolhas:** devagar no 02, rápido no 06. Use a lista do `index.html` (`lines`).
- **Trovão:** um clarão na tela a cada morte citada no 06 (sátiro, segunda namorada, melhor amigo).
- **Evangeline:** reflexo espelhado e apagado no meio do 06, com a legenda espelhada "você não me deixou descansar". Some quando a pessoa toca ou passa o mouse e volta depois de 4 s.
- **Olho de tigre:** no 07, um SVG de olho dourado que acende junto com o trecho "olho de tigre, dourado" e apaga em cerca de 3 s.
- **Final do 09:** só a frase "E ela quer isso, cansada.", sozinha numa tela escura.

### Ficha (aberta pelo botão de menu)

Copie do `index.html`, seção `.ficha`: nome, pai, mãe, avô, poderes (com "controle da água" riscado e a palavra "revogado"), magia, marcas, olho esquerdo, onde lutou, lados, hoje e o que quer.

## Regras

- **Texto:** não altere. A oralidade é proposital ("pra", "odiava ela", "trazer ele de volta").
- **Quebra de linha:** nenhuma linha pode terminar em palavra curta (a, as, o, os, e, de etc.). Mantenha o script de espaço inseparável do `index.html` e use `text-wrap: pretty`.
- **Sons:** nenhum.
- **Movimento:** tudo desliga com `prefers-reduced-motion`.
- **Imagens:** nada de logos ou artes oficiais de Percy Jackson.
- **Rodapé:** "Personagem original no universo mitológico. Face claims e imagens de referência usadas sem fins comerciais."
- **Acessibilidade:** alvos de toque de no mínimo 44 px, foco visível e nada de rolagem horizontal em 360 px.
