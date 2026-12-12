# Faroleiro

Um jogo da **Underdog Games**.

Jogo de navegador: gire a luz do farol para os navios enxergarem as rochas e chegarem ao porto, e espante o dragão.

## Como jogar
Abra o `index.html` no navegador. Não precisa instalar nem compilar nada.

- Mouse ou dedo: gira o feixe (perto = largo e curto, longe = fino e comprido)
- Setas ou WASD: o mesmo pelo teclado
- Espaço: clarão
- Velas pretas = pirata: deixe no escuro para bater nas rochas (+2); com luz ele desvia e invade a ilha (perde uma vida). Aparece a partir da noite 2
- P ou Esc: pausa

## Código
Tudo fica no `index.html`: regras do jogo, mini motor 3D em canvas, sons e os modelos 3D já convertidos para dados.

| Para mudar | Procure por |
|---|---|
| Dificuldade das noites | `comecarNoite`, `novoBarco` |
| Melhorias | `MELHORIAS` |
| Dragão | `moverMonstros` |
| Clarão | `clarear` |
| Desenho da cena | `desenhar` |
| Abertura da Underdog Games | `abertura Underdog Games` |

## Ideias para depois
- Dragão que cospe fogo, ou um chefe a cada 5 noites

## Créditos (todos CC0)
- Navio, rochas, palmeiras e doca: Pirate Kit, de [Kenney](https://kenney.nl/assets/pirate-kit)
- Dragão: [Dragon, de Quaternius](https://poly.pizza/m/VBvzjFIYws)
