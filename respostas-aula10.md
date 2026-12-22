# Respostas - Aula 10: caixas e posicionamento

> Valores calculados a partir do CSS. Confira no DevTools com o HTML do professor e ajuste se o seu navegador mostrar algo diferente.

## Etapa 1 - Modelo de caixas
| Amostra | Conteúdo | Até a borda | Com margens laterais |
|---|---|---|---|
| `.caixa-conteudo` (content-box) | 240px | 240 + 2×20 + 2×4 = **288px** | 288 + 2×12 = **312px** |
| `.caixa-borda` (border-box) | 240 − 2×20 − 2×4 = **192px** | **240px** | 240 + 2×12 = **264px** |

## Etapa 2 - Margens
O intervalo entre os parágrafos é de **40px**, e não 64px (24 + 40): margens verticais adjacentes em bloco colapsam e prevalece a maior. Na horizontal (etapa 1) as margens se somam. `flow-root` isola o contêiner, mas não impede o colapso entre os dois parágrafos irmãos.

## Etapa 3 - em e rem
Fonte raiz: 16px.

| Fonte das amostras | Padding com `1em` | Padding com `1rem` |
|---|---|---|
| 20px | 20px | 16px |
| 24px (teste) | 24px | 16px |

`em` acompanha a fonte do próprio elemento; `rem`, a fonte da raiz.

## Etapa 4 - Dimensões percentuais
- Pai 240×160px: filho **120×80px**.
- Pai com `height: auto`: a largura continua 120px, mas `height: 50%` passa a se comportar como `auto` (altura do conteúdo, ou 0 se vazio), pois não há altura definida para servir de referência.
- `max-width: 100%`: se houver menos de 240px disponíveis, o pai encolhe para caber, e o filho fica com metade dessa nova largura.

## Etapa 5 - Conteúdo excedente
| Valor | Efeito |
|---|---|
| `visible` | o excedente aparece fora da caixa e pode sobrepor o que vem depois |
| `hidden` | o excedente é recortado, sem barra de rolagem |
| `clip` | o excedente é recortado e não há rolagem de nenhum tipo |
| `scroll` | recorta e mantém o mecanismo de rolagem sempre presente |
| `auto` | rolagem só quando necessário (valor final) |

`hidden` ainda permite rolagem programática (por script) e cria um contexto de formatação de bloco. `clip` não permite rolagem programática e, sozinho, não cria esse contexto. Com `auto`, os avisos devem ser percorridos com Tab (foco na região) e setas.

## Etapa 6 - Fluxo e posicionamento relativo
| `position` de B | Reserva espaço? | C muda? | Offsets |
|---|---|---|---|
| `relative` | sim, no lugar original | não | deslocam B a partir do lugar original |
| `static` | sim | não | ignorados |
| `absolute` | não | sim, sobe | relativos a `.palco-fluxo` (ancestral posicionado) |

## Etapa 7 - Selos
`position: relative` no cartão faz dele o bloco de referência do selo. Sem isso, o selo usa um ancestral posicionado ou o bloco inicial da página, e os selos podem se amontoar no topo. O selo absoluto não ocupa espaço, por isso o `padding-top: 4rem` reserva a área e evita cobrir o título.

## Etapa 8 - Indicador fixo
O indicador fica preso ao viewport do documento embutido (iframe): não se move ao rolar esse documento e acompanha o iframe ao rolar a página principal. Não reserva espaço no fluxo, por isso há `padding` à direita e embaixo. `absolute` também sai do fluxo, mas se posiciona em relação ao ancestral posicionado (ou bloco inicial) e rola junto com o conteúdo.

## Etapa 9 - Título aderente
Sem `top: 0`, o título rola junto e não gruda. O sticky conserva seu espaço no fluxo e tem como referência a área de rolagem `.programacao-rolavel`, limitado ao seu bloco contêiner. O indicador fixo usa o viewport do documento e não reserva espaço.

## Etapa 10 - float, clear e contenção
- **Linhas de texto:** contornam a figura flutuante.
- **Sem `clear`:** o parágrafo final pode subir para o lado da figura, se houver espaço. Com `clear: both`, começa abaixo dela.
- **Sem `flow-root`:** se a figura for mais alta que o texto, o artigo não a contém e ela ultrapassa o contorno. Com `flow-root`, a altura do artigo inclui a figura.
- `clear` não desativa o float: ele só empurra o próprio elemento para baixo dos flutuantes anteriores. A figura continua flutuando.

## Etapa 11 - Camadas
| A | Filho de A | Resultado |
|---|---|---|
| 1 | 99 ou 999 | B (2) fica acima de A e do filho |
| 3 | 99 | A e o filho ficam acima de B |
| auto | 99 | A não cria contexto: filho fica acima de B, e B acima de A |
| 0 | 99 | A cria contexto: B fica acima de A e do filho |

Com A em `1` ou `0`, o `z-index` do filho só vale dentro de A.

## Etapa 12 - Verificação de acessibilidade
Verificação: navegar com Tab e Shift+Tab e testar em 360px e com zoom de 200%.
Resultado: _(preencher após testar: foco visível, acesso às regiões roláveis e ao documento embutido, títulos sem sobreposição)_

## Respostas finais
**1.** Com `content-box`, `width` define só o conteúdo. `width: 100%` já ocupa toda a largura disponível, e padding, bordas e margens são somados por fora. Com `border-box`, padding e borda entram na `width`, mas a margem continua por fora.

**2.** `max-height` limita o tamanho da caixa; `overflow` decide o que fazer com o que não cabe. Em `.avisos`, `max-height: 9rem` impede a caixa de crescer e `overflow: auto` permite rolar até o restante.

**3.** `static`, `relative` e `sticky` mantêm o espaço no fluxo; `absolute` e `fixed` não. O `float` é um caso à parte: sai do fluxo de blocos, mas as linhas de texto ao redor desviam dele.

**4.** A (`position: absolute` com `z-index: 1`) cria um contexto de empilhamento. O filho é ordenado dentro dele, e o conjunto inteiro disputa com B no nível 1, que perde para 2.

**5.** `float`, posicionamento e `z-index` mudam onde e sobre o que o elemento é pintado, mas não a ordem do HTML. Leitor de tela e Tab seguem o documento, que pode divergir do que se vê.
