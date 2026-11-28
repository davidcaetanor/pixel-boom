# PixelBoom

Jogo multiplayer de arena em grade, em pixel art, para navegador. 
Até 8 jogadores por sala, entre pessoas e bots, em rodadas curtas de bombas, caixas e itens.

**Jogue em [pixelboom.davidcaetano.tech](https://pixelboom.davidcaetano.tech/)**

![Personagens](documents/figuras/figura-3-personagens.png)

## Como se joga

Cada jogador abre caminho pelas caixas com bombas, coleta itens e tenta ser o
último de pé. 
A explosão se espalha em cruz e detona outras bombas no caminho.
Depois de 90 segundos a arena começa a se fechar em anéis, de fora para dentro.

- Itens de bomba extra, alcance extra e impulso de velocidade.
- Cinco layouts de arena, um sorteado por rodada, com caixas em posições aleatórias.
- Séries em melhor de 1, 3, 5 ou 7 rodadas, com duelo de desempate.
- Bots em dois níveis, normal e difícil.
- Salas privadas por código de acesso.

| Ação | Teclado | Celular |
|---|---|---|
| Mover | WASD ou setas | direcional à esquerda |
| Soltar bomba | Espaço | botão à direita |

No celular, o jogo roda na horizontal.

![Layouts da arena](documents/figuras/figura-2-layouts-da-arena.png)

## Arquitetura

O servidor decide a partida. O navegador envia apenas os comandos do jogador, e a
mesma simulação roda nos dois lados: no servidor, como autoridade, e no cliente,
para responder na hora ao próprio jogador.

![Pacotes e dependências](documents/figuras/figura-1-pacotes-e-dependencias.png)

O pacote `shared` não depende de navegador, rede nem relógio. A simulação avança
em passo fixo de 30 Hz, e todo sorteio usa um gerador com semente.

## Stack

| Pacote | Tecnologias |
|---|---|
| shared | TypeScript, Vitest |
| server | Node.js 22, Colyseus |
| client | Phaser 4, Vite |
| produção | Docker, Caddy |

## PRD

O jogo roda em uma VPS própria. O `Dockerfile` da raiz gera uma imagem única, que
serve o cliente e o servidor. A configuração fica em `deploy/`.

## DEV

Requer Node.js versão >= 22.

    pnpm install
    pnpm --filter @pixelboom/shared build
    pnpm dev:server
    pnpm dev

O cliente abre em `http://localhost:5173`. Com `pnpm check` é possível rodar lint,
verificação de tipos e os testes da simulação, necessários para passar na esteira.

## Documentação

A [documentação técnica](documents/documentacao-tecnica.pdf), no padrão ABNT,
descreve a arquitetura, as regras de negócio, os algoritmos e a validação do
projeto.

## Equipe

Projeto da disciplina Usabilidade, Desenvolvimento Web, Mobile e Jogos, da
Universidade São Judas Tadeu, com os cursos de Análise e Desenvolvimento de
Sistemas, Sistemas de Informação e Gestão da Tecnologia de Informação.

- David S Caetano Ribeiro
- Giovanni Ventecinco da Silva
- Igor Euripedes
- Leonardo Thadeo Reis
- Luna Matunaga Silvestre
- Matheus Teixeira G Soares de Lima
- Pedro Henrique R Picinin

Professores: Luiz Felipe Zanin Garcia e Daniel Sant Anna Consiglieri.
