# Visão Geral

Tecnología Utilizada: Python + Pygame
Descrição: Implementação um jogo de plataforma em que o jogador controla Platman, um ser , que deve atravessar um nível,  e derrotar inimigos enquanto tenta chegar ao objetivo, o qual seria salvar "Platwoman", sua amiga.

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

Movimentação em escada. (Removido)

Leitura de escrituras em pedras antigas. (Removido)

Inimigos e Obstáculos:

Inimigos com padrões de movimentação. (OK)

Obstáculos como buracos, plataformas móveis e espinhos. (Ok, Removido, Removido)

### Interface Gráfica:

Renderização dos níveis com tiles gráficos. (OK)

Display de pontuação, vidas restantes e timer. (Removido, Removido, OK)

Telas de início, pausa e tela de morte. (OK, OK , OK)

### Extras:

Efeitos sonoros (pulo, morte, derrota de inimigos, fim de nível, atravessar portal). (OK)

Música tema em fundo. (OK)

Sistema de níveis com aumentos de dificuldade progressiva. (Removido)

Easter Egg. (OK)

# 2.2 Arquitetura do Código


Platman/ 

├── principal.py             # Ponto de entrada (inicialização do jogo)       
├── tela.py             # Lógica principal (estado do jogo, loop principal)         
├── player.py           # Definição e lógica do player        
├── inimigo.py          # Definição e comportamento dos inimigos        
├── portao.py            # Gerenciamento das fases       
├── config.py        # Gerenciamento das configurações

├── pulo.py        # Gerenciamento do pulo duplo e aéreo

├── voz_comando.py        # Gerenciamento dos comandos de voz

├── fases.py        # Gerenciamento das fases e posicionamento das plataformas/inimigos

├── plataformas.py        # Criação e manipulação das plataformas    

>boss

>sons_musicas

>sprites

# 3. Etapas de Entrega (Cronograma Detalhado)

## Etapa 1: Protótipo Básico (Mês 1-2)

Configuração do ambiente (Python 3.13, Pygame 2.6.1+). (OK) (OBS: Houve alterações no Python usado para atender ao comando de voz, a versão a ser usada deve ser o 3.13)

Estrutura inicial do projeto (módulos principais). (OK)

Implementação do motor de movimentação de Platman. (OK)

## Etapa 2: Lógica do Jogo (Mês 3-4)

Implementação de coleta de  power-ups. (OK)

Lógica de inimigos e interações. (OK, OK)

Detecção de colisões e Tela de Morte. (OK)

## Etapa 3: Polimento (Mês 5-6)

Menus e telas auxiliares. (OK, OK) 

Sistema de aumento de dificuldade. (Removido)

Efeitos sonoros e música de fundo. (OK) 

## Etapa 4: Testes e Entrega Final (Mês 7-8)

Testes de jogabilidade e feedback dos usuários. (OK)

Correção de bugs e otimizações de performance. (OK)

Documentação final (README.md + comentários no código). (Não usado)


# 4. Requisitos Técnicos

pygame 2.6.1
python 3.13

# 5. Elementos Que não Aparecerão no Jogo

Cutscenes.

Barras de Vida.

Contadores de Morte e Vida.

Aumento da velocidade do personagem pela tecla (SHIFT).

Sistema de conversa.

Plataformas móveis e Inimigos de longo alcance.


