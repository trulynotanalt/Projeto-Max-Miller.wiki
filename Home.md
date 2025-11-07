# Visão Geral

Tecnología Utilizada: Python + Pygame
Descrição: Implementação um jogo de plataforma em que o jogador controla Platman, um ser , que deve atravessar diversos níveis,  e derrotar inimigos enquanto tenta chegar ao objetivo, o qual seria salvar "Pedro", seu amigo.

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

Movimentação lateral (esquerda e direita). (OK)

Pulo (com variação de altura dependendo do tempo pressionado). (OK)

Queda e gravidade . (OK)

### Interações:

Detecção de colisões com inimigos e objetos. (OK)

Movimentação em escada. (Em desenvolvimento)

Leitura de escrituras em pedras antigas. (Em desenvolvimento)

Inimigos e Obstáculos:

Inimigos com padrões de movimentação. (OK)

Obstáculos como buracos, plataformas móveis e espinhos. (Ok, Em desenvolvimento, Em desenvolvimento)

### Interface Gráfica:

Renderização dos níveis com tiles gráficos. (OK)

Display de pontuação, vidas restantes e timer. (Em desenvolvimento, Em desenvolvimento, Em desenvolvimento)

Telas de início, pausa e tela de morte. (OK, Em desenvolvimento, OK)

### Extras:

Efeitos sonoros (pulo, morte, derrota de inimigos, fim de nível, atravessar portal). (Em desenvolvimento)

Música tema em fundo.

Sistema de níveis com aumentos de dificuldade progressiva.

Easter Egg. (Em Desenvolvimento)

# 2.2 Arquitetura do Código


Platman/ 

├── principal.py             # Ponto de entrada (inicialização do jogo)       
├── tela.py             # Lógica principal (estado do jogo, loop principal)         
├── player.py           # Definição e lógica de do player        
├── inimigo.py          # Definição e comportamento dos inimigos        
├── portao.py            # Gerenciamento dos níveis e tiles       
├── constants.py        # Constantes (cores, tamanhos)   
├── constants.py        # Constantes (cores, tamanhos)     
├── ui/                 # Interface do usuário       
│   ├── render.py       # Renderização gráfica (Pygame)         
│   └── sounds.py       # Gerenciamento de áudio

    
    
# 3. Etapas de Entrega (Cronograma Detalhado)

## Etapa 1: Protótipo Básico (Mês 1-2)

Configuração do ambiente (Python 3.11.9, Pygame 2.6.1+). (OK)

Estrutura inicial do projeto (módulos principais). (OK)

Implementação do motor de movimentação de Platman. (OK)

## Etapa 2: Lógica do Jogo (Mês 3-4)

Implementação de coleta de  power-ups. (Em Desenvolvimento)

Lógica de inimigos e interações. (OK, Em Desenvolvimento)

Detecção de colisões e Tela de Morte. (OK)

## Etapa 3: Polimento (Mês 5-6)

Menus e telas auxiliares. (OK, Em Desenvolvimento) 

Sistema de aumento de dificuldade. (OK)

Efeitos sonoros e música de fundo. (Em Desenvolvimento) 

## Etapa 4: Testes e Entrega Final (Mês 7-8)

Testes de jogabilidade e feedback dos usuários. (OK)

Correção de bugs e otimizações de performance.

Documentação final (README.md + comentários no código).


# 4. Requisitos Técnicos

pygame 2.6.1
python 3.11.9

# 5. Elementos Que não Aparecerão no Jogo

Cutscenes.

Barras de Vida.

Contadores de Morte e Vida.

Aumento da velocidade do personagem pela tecla (SHIFT).


