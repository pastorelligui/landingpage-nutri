# NutriVida

## Direção visual

A página apresenta a consulta nutricional online a quem quer reorganizar a alimentação e precisa entender o atendimento antes de marcar. A ação principal é consultar horários. O efeito de rolagem mostra o preparo de uma refeição comum e acompanha a passagem da consulta para as escolhas na cozinha.

A referência material é uma mesa posta à luz da janela. Papel creme, linho e cerâmica orientam o fundo claro e a paleta. A ação usa verde oliva e o restante usa tons de papel e tinta. Fraunces dá voz editorial aos títulos e DM Sans mantém o texto e os controles legíveis. As fotografias de prato e caderno são ilustrativas.

| Papel | Claro | Escuro |
| --- | --- | --- |
| Papel | `#f6f4eb` | `#191e17` |
| Superfície | `#e8ead7` | `#252f21` |
| Tinta | `#222b1c` | `#f7f2de` |
| Tinta secundária | `#4c5542` | `#d0d4be` |
| Ação | `#364927` | `#c8d8a9` |

Os valores editáveis estão em `styles.css`. A base de espaçamento é de 8 px. A grade de 12 colunas alterna texto e fotografia, lista vertical e blocos de leitura. As margens externas fluidas protegem a largura de leitura em telas estreitas. Use pelo menos 44 px de altura em controles e 52 px na ação principal.

## Capítulos

| Capítulo | Pergunta respondida | Composição |
| --- | --- | --- |
| Abertura | Esse atendimento faz sentido para mim? | Texto e chamada à esquerda, prato do dia a dia à direita. O CTA vem antes da foto no celular. |
| Consulta | O que acontece depois que eu marcar? | Introdução em cinco colunas seguida de uma lista em seis colunas. No celular a sequência é vertical. |
| Alimentação na prática | Como levo a consulta para a minha rotina? | Preparo de uma refeição em tela ampla, com um título e uma explicação legíveis sobre o vídeo. |
| Sobre | Quem atende? | Fotografia editorial de caderno à esquerda e apresentação de Mariana à direita. |
| Dúvidas | O que preciso saber antes de marcar? | Perguntas expansíveis nativas, acessíveis por teclado. |
| Agendamento | Como consulto horários e valores? | Painel verde com o canal de contato ou a mensagem de disponibilidade. |

## Operação

- Sirva a raiz do projeto em hospedagem estática. A pasta `media/` deve acompanhar `index.html`, `styles.css` e `site.js`.
- Ative o agendamento preenchendo `bookingNumber` no início de `site.js` com o número oficial no formato `55DDNNNNNNNNN`, somente dígitos. Sem o número, a página mostra o aviso de disponibilidade e os CTAs direcionam para a seção de agendamento.
- Antes de oferecer atendimento real, confirme o nome e dados profissionais de exibição, incluindo CRN. Adicione foto de Mariana apenas se for fornecida e autorizada.
- Os vídeos H.264 são mudos e têm quadro-chave a cada oito quadros. Os valores `155svh` e `150svh` de `.film.is-interactive` determinam a distância de rolagem em cada versão. O motor usa a capa em caso de falha, economia de dados ou preferência por movimento reduzido.
- Vídeo de [Mikhail Nilov, Pexels](https://www.pexels.com/video/a-young-woman-preparing-a-vegetable-salad-6707706/), recortado para mostrar apenas a preparação. Fraunces e DM Sans são distribuídas com as licenças em `media/`.

## Verificação de alterações

Revise a primeira dobra em 360 × 640, 390 × 844 e 1440 × 900, nos dois temas. Confirme largura sem rolagem lateral, visibilidade do CTA e navegação com Tab e Enter. Compare o vídeo ao avançar e voltar na rolagem. Ative a preferência por movimento reduzido e confira que a capa aparece sem carregar o MP4.
