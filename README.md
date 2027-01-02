# Reino de Rabisco

Tower defense de fantasia medieval para celular e computador. Os monstros saem do portal e correm até o castelo do rei; você posiciona os heróis, monta o labirinto e escolhe quem enfrenta cada onda.

- Campo de 8 casas de largura por 11 de comprimento
- Mundo 1, Campos Verdes: fases 1-1 a 1-10, cada uma com um número definido de ondas
- Relevo que muda o jogo: morros, baixadas, água e pontes
- Mapa do mundo, com até 3 estrelas por fase
- Cada onda só começa quando o jogador chama, com uma barra mostrando quantos inimigos faltam
- O labirinto pode alongar o caminho, mas nunca fechá-lo
- Prévia de quantos inimigos vêm em cada onda
- Poucos inimigos por onda, fortes e animados: 10 tipos, cada um com uma habilidade própria
- 8 heróis indestrutíveis, liberados ao vencer fases, com 7 tipos de ataque
- 3 níveis por herói, com visual próprio, barra de nível e uma maestria no nível 3
- Livro com vida, velocidade, habilidade, fraquezas e resistências
- 3 níveis de dificuldade: fácil, normal e difícil
- Salva fases vencidas e estrelas no próprio navegador

## Rodar

Abra o `index.html` no navegador. Não há dependências nem etapa de build.

## Balanceamento

Custos, dano, vida e fraquezas ficam no início do script, na seção "Dados de balanceamento". As fases ficam logo depois, em "Fases": cada uma tem um mapa desenhado com texto (`.` grama, `^` morro, `_` baixada, `~` água, `B` ponte), o ouro inicial e a lista de ondas.
