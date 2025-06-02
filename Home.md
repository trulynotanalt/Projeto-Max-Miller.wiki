# Visão Geral

Tecnología Utilizada: Python + Pygame
Descrição: Implementação um jogo de plataforma em que o jogador controla Platman, um ser , que deve atravessar diversos níveis,  e derrotar inimigos enquanto tenta chegar ao objetivo.

Objetivo: Criar uma versão funcional e modular de um jogo de plataforma comum com recursos fundamentais (movimentação, coleta de itens, inimigos, níveis) e que permita melhorias e expansões futuras.

# Descrição Detalhada do Projeto

# 1.1 O que é Platman?

Platman é um jogo de plataforma genérico onde você guia o personagem, Platman, para os objetivos das respectivas fases, o jogo se baseia em elementos de vários outros jogos como Mario e algumas mecânicas do jogo "Hollow Knight" que por mais que não tenha foco em plataformas, o jogo apresenta elementos
de jogos de plataforma.

Curiosidade: Platman recebe esse nome pois é uma mistura de "platform" palavra em inglês que foi abreviada para "plat" e "man" que significa homem
dando assim, o nome de homem-plataforma, pois o jogo se baseia em plataformas.

# 2.1 Funcionalidades Principais

### Motor do Jogo:

Movimentação:

Movimentação lateral (esquerda e direita).

Pulo (com variação de altura dependendo do tempo pressionado).

Queda e gravidade .

### Interações:

Detecção de colisões com inimigos e objetos.

Movimentação em escada.

Leitura de escrituras em pedras antigas.

Inimigos e Obstáculos:

Inimigos com padrões de movimentação.

Obstáculos como buracos, plataformas móveis e espinhos.

### Interface Gráfica:

Renderização dos níveis com tiles gráficos.

Display de pontuação, vidas restantes e timer.

Telas de início, pausa e game over.

### Extras:

Efeitos sonoros (pulo, morte, derrota de inimigos, fim de nível).

Música tema em fundo.

Sistema de níveis com aumentos de dificuldade progressiva.

# 2.2 Arquitetura do Código


Platman/ 

├── main.py             # Ponto de entrada (inicialização do jogo)       
├── game.py             # Lógica principal (estado do jogo, loop principal)         
├── player.py           # Definição e lógica de do player        
├── enemies.py          # Definição e comportamento dos inimigos        
├── level.py            # Gerenciamento dos níveis e tiles       
├── constants.py        # Constantes (cores, tamanhos)     
├── ui/                 # Interface do usuário       
│   ├── render.py       # Renderização gráfica (Pygame)         
│   └── sounds.py       # Gerenciamento de áudio

    
    
# 3. Etapas de Entrega (Cronograma Detalhado)

## Etapa 1: Protótipo Básico (Mês 1-2)

Configuração do ambiente (Python 3.11.9, Pygame 2.6.1+).

Estrutura inicial do projeto (módulos principais).

Implementação do motor de movimentação de Platman (sem interações).

## Etapa 2: Lógica do Jogo (Mês 3-4)

Implementação de coleta de  power-ups.

Lógica de inimigos e interações.

Detecção de colisões e sistema de game over.

## Etapa 3: Polimento (Mês 5-6)

Menus e telas auxiliares (pausa/game over).

Sistema de níveis com aumento de dificuldade.

Efeitos sonoros e música de fundo.

## Etapa 4: Testes e Entrega Final (Mês 7-8)

Testes de jogabilidade e feedback dos usuários.

Correção de bugs e otimizações de performance.

Documentação final (README.md + comentários no código).


# 4. Requisitos Técnicos

pygame 2.6.1
python 3.11.9


