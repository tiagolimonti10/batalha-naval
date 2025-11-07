# Jogo de Batalha Naval (C)

Projeto didático em C.

## Regras
- Tabuleiro 5x5
- 3 navios (tamanho 1) posicionados aleatoriamente
- 10 tiros para afundar todos
- Entrada: `linha coluna` (0..4)
- Saída: `X`=acerto, `~`=água, `.`=desconhecido

## Como executar
### Linux/macOS/Codespaces
```bash
gcc -Wall -Wextra -O2 -o batalha_naval batalha_naval.c
./batalha_naval
```
### Windows (MinGW)
```bat
gcc -Wall -Wextra -O2 -o batalha_naval.exe batalha_naval.c
batalha_naval.exe
```

## Link do GitHub
https://github.com/tiagolimonti10/batalha-naval-c
