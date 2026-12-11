# Trilha dos Sons

Recurso Educacional Digital (RED) para trabalhar a **consciência fonológica** na Educação Infantil e nos Anos Iniciais do Ensino Fundamental. É um jogo feito no [Scratch](https://scratch.mit.edu) em que a criança **ouve** uma palavra e escolhe, entre três opções, a letra, a sílaba ou a escrita correta.

Projeto desenvolvido na disciplina **UCE II – Ferramentas Computacionais** do 4º período do curso de Sistemas de Informação em conjunto com a turma de Pedagogia, ambos curso do IFNMG - Campus Salinas.

> **Jogar online:** https://scratch.mit.edu/projects/1450150381

---

## O problema

Muitas crianças têm dificuldade de perceber que o **som** de uma palavra nem sempre corresponde de forma direta à sua **escrita**. Um exemplo clássico é a palavra CASA, escrita com S mas pronunciada com som de Z. Essa dificuldade afeta a leitura, a escrita e o autoditado.

## O que o jogo faz

A criança escolhe um nível, ouve a pergunta e a palavra, e toca em uma das três opções. Se errar, o jogo avisa e ela **tenta de novo até acertar**. No final, ouve o resultado.

### Níveis

| Nível | Atividade | Exemplo |
|---|---|---|
| Infantil | Com qual **letra** começa a palavra? | bola → B |
| 1º ano | Com qual **sílaba** começa a palavra? | faca → FA |
| 2º e 3º anos | **Como se escreve** a palavra? (autoditado) | casa → CASA (e não CAZA ou KASA) |

Cada nível tem **10 palavras**:

- **Infantil:** bola, sapo, mala, gato, pato, dado, fogo, tomate, vaca, nuvem
- **1º ano:** faca, lua, dedo, bolo, pipa, mapa, sofá, vela, lápis, sino
- **2º e 3º anos:** casa, chave, gelo, caixa, rosa, mesa, peixe, girafa, cebola, queijo

### Funcionalidades

- Escolha por **botões**, sem digitar.
- **Áudio** em tudo: menu, pergunta, palavra, cada opção, acerto, erro e resultado final.
- Botão 🔊 para **ouvir a palavra de novo**.
- **Tentativas ilimitadas**: a criança só avança quando acerta.
- **Ordem aleatória** das palavras e das opções a cada partida.
- **Imagem** de cada palavra.
- **Placar em tempo real** (palavra atual, acertos e erros) e quadro de **palavras erradas**, para o professor acompanhar.
- Textos em **caixa alta**, seguindo sugestão da turma de Pedagogia.
- Tela final com áudio conforme o número de acertos de primeira, e botão para jogar de novo.

### Decisão pedagógica importante

No nível de autoditado, as três opções de cada palavra **soam igual** e diferem só na escrita (CASA, CAZA, KASA). Assim, a criança precisa decidir pela grafia, e não pelo som. Por isso o áudio tocado ao selecionar qualquer opção é o da própria palavra.

---

## Como usar

### Opção 1: online
Abra o link do projeto no Scratch (acima) e clique na **bandeira verde**.

### Opção 2: no seu computador
1. Baixe o arquivo [`projeto/Trilha_dos_Sons.sb3`](projeto/Trilha%20dos%20Sons.sb3).
2. Abra o [editor do Scratch](https://scratch.mit.edu/projects/editor/) ou o Scratch Desktop.
3. Use **File → Load from your computer** e escolha o arquivo.
4. Clique na **bandeira verde** e escolha o nível.

Use fones ou caixas de som: o jogo depende do áudio.

### Sugestão de uso em sala
- Individual ou em duplas, em computador ou tablet, com o professor como mediador.
- O professor escolhe o nível de acordo com a turma e observa o quadro de palavras erradas para identificar quais sons geram mais dificuldade.

---

## Estrutura do repositório

```
trilha-dos-sons/
├── README.md
├── projeto/
│   └── Trilha dos Sons.sb3      # projeto final do Scratch (código-fonte em blocos)
├── audios/                      # 86 áudios usados no jogo (MP3)
├── prototipo-web/
│   └── Trilha dos Sons.html     # protótipo inicial em HTML (primeira etapa do projeto)
└── docs/                        # documento de orientações de acesso e utilização
```

O arquivo `.sb3` já contém todos os áudios e imagens. A pasta `audios/` serve como **backup e para reaproveitamento**. Já a pasta das imagens não foi incluída pelo fato de ter sido utilizado os emojis do projeto **Noto Emoji**, da Google, distribuídos sob licença livre.

### Nomes dos áudios

| Tipo | Nome do arquivo |
|---|---|
| Perguntas | `pergunta_letra`, `pergunta_silaba`, `pergunta_escrita` |
| Palavras | `palavra_bola`, `palavra_sofa`, `palavra_lapis`… (minúsculas, sem acento) |
| Letras | `letra_b`, `letra_d`… |
| Sílabas | `silaba_fa`, `silaba_va`… |
| Menu e feedback | `escolha_dos_niveis`, `acerto`, `erro`, `fim` |
| Resultado final | `acertos_0` a `acertos_9`, `acertou_todas` |

---

## Como acrescentar palavras

No editor do Scratch, no ator **Coruja** (script principal), cada nível tem as listas abaixo. Elas precisam ficar **na mesma ordem**:

| Lista | O que acrescentar por palavra |
|---|---|
| `banco` | a palavra (minúsculas, sem acento), por exemplo `mesa` |
| `exibir` | a palavra em caixa alta, para o quadro de erradas |
| `respostas` | a resposta certa (a letra, a sílaba ou a escrita) |
| `opcoes` | **3** opções, incluindo a certa |
| `falas` | **3** nomes de áudio, um por opção |

Depois:
1. Importe o áudio da palavra (e os das opções, nos níveis 1 e 2) na aba **Sounds** do ator **Coruja**, com o mesmo nome usado nas listas.
2. Crie uma fantasia para cada opção nova nos atores **Opcao1, Opcao2 e Opcao3**, com o mesmo nome do texto da opção.
3. Crie uma fantasia da palavra no ator **Imagem** (nome igual à palavra) e outra no ator **Quadro** (para o quadro de erradas).

**Atenção:** os áudios de resultado final (`acertos_0` a `acertos_9`, `acertou_todas`) foram gravados para **10 palavras por nível**. Se mudarem esse número, será preciso regravá-los.

No nível de autoditado, como sugestão use apenas opções que **soem igual** à palavra (erros de escrita comuns, como S/Z, X/CH, G/J).

---

## Tecnologias e materiais

- **Scratch 3** (programação em blocos), com a extensão de caneta usada no quadro de erradas.
- Áudios: Gravados e gerados pelos sites TTS MAKER (https://ttsmaker.com/br) e SpeechGen.io (https://speechgen.io/pt/).
- Imagens das palavras: emojis do projeto **Noto Emoji**, da Google, distribuídos sob licença livre (confirme os termos em [github.com/googlefonts/noto-emoji](https://github.com/googlefonts/noto-emoji)). A imagem da mesa foi desenhada para o projeto.
- O projeto foi desenvolvido com **apoio do Claude (Anthropic)**, usado para gerar e ajustar o projeto no Scratch.

## Limitações e próximos passos

- Gravar os áudios com voz de professor, em especial o **som** das letras (e não o nome).
- Ampliar o banco de palavras e os níveis.
- Painel do professor com histórico de desempenho por aluno ou turma.
- Testar o recurso com crianças e ajustar a partir das observações.

## Autores

- Gustavo Henrique Oliveira Pestana
- Gabriel Pereira Soares
- Isly do Nascimento Neres
- Kauan Pereira Rocha

Disciplina: UCE II – Ferramentas Computacionais · [IFNMG - Campus Salinas] · [2026/2º Semestre]

## Licença

Licença Creative Commons para materiais educacionais.
