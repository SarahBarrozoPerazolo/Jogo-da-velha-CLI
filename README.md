# Jogo da Velha (CLI)

Implementação do clássico **Jogo da Velha** executada via terminal, desenvolvida em Python com foco na estruturação modular de código, manipulação de matrizes e lógica de decisão para partidas contra o computador.

## Objetivos de Aprendizado
Este projeto foi desenvolvido sem interface gráfica para consolidar fundamentos essenciais de programação:
* **Arquitetura Modular:** Divisão clara entre regras do tabuleiro (`tabuleiro.py`), inteligência de jogada da máquina (`jogadores.py`) e controle de fluxo/estado (`main.py`).
* **Mapeamento de Coordenadas:** Uso de dicionário (`POSITIONS`) para traduzir entradas numéricas simples (1 a 9) em coordenadas de matriz bidimensional `(linha, coluna)`.
* **Programação Funcional & List Comprehensions:** Filtragem dinâmica de posições disponíveis no tabuleiro para tomada de decisão da CPU e verificação de condições de vitória com `all()`.
* **Tratamento de Exceções e Validação:** Proteção contra entradas inválidas (`ValueError`) e bloqueio de jogadas em casas já ocupadas.

## Mecânicas e Funcionalidades
* **Dois Modos de Jogo:**
  * **Jogador vs. Jogador (PvP):** Partidas locais alternando turnos entre `X` e `O`.
  * **Jogador vs. Computador (PvE):** Modo solo onde a CPU avalia as casas livres em tempo real para realizar sua jogada.
* **Sistema de Placar Contínuo:** Contabiliza vitórias de `X`, vitórias de `O` e empates ao longo de múltiplas rodadas consecutivas, exibindo o resumo final ao encerrar.
* **Verificação Automática:** Detecção imediata de vitórias (linhas, colunas e diagonais) e empate por tabuleiro completo.

##  Estrutura do Projeto
* `main.py`: Gerencia o menu inicial, seleção de símbolos (`X` ou `O`), loop de rodadas, alternância de turnos e placar acumulado.
* `tabuleiro.py`: Contém o mapeamento de posições (`POSITIONS`), renderização visual no terminal, validação de movimentos e verificação de vitória/empate.
* `jogadores.py`: Implementa a lógica de escolha de jogadas do computador com base nas posições disponíveis.

## Como Executar
1. Certifique-se de ter o **Python 3** instalado.
2. Clone o repositório:
   ```bash
   git clone [https://github.com/SarahBarrozoPerazolo/Jogo-da-velha.git](https://github.com/SarahBarrozoPerazolo/Jogo-da-velha.git)
