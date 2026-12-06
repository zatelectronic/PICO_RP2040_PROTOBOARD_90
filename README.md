<div align="center">

<img src="imagem_1.png" alt="RASPBERRY PI PICO PROTOBOARD 90° — render 3D" width="920"/>

# RASPBERRY PI PICO PROTOBOARD 90°

### Raspberry Pi Pico de 40 pinos, em pé na protoboard

**40 pinos expostos · encaixe removível · mais espaço para criar**

[![KiCad](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB](https://img.shields.io/badge/PCB-2%20camadas-426FB6)](#especifica%C3%A7%C3%B5es-da-pcb)
[![Montagem](https://img.shields.io/badge/Montagem-100%25%20PTH-blueviolet)](#lista-de-materiais)
[![Parceria](https://img.shields.io/badge/Parceria-NextPCB-e53935)](#parceria-nextpcb-e-zat-electronic)
[![Projeto](https://img.shields.io/badge/Projeto-ZAT%20ELECTRONIC-black)](https://github.com/zatelectronic)
[![Brasil](https://img.shields.io/badge/Projetado%20no-Brasil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b)](.)

**ZAT ELECTRONIC × NextPCB** · Projeto de hardware aberto · Osasco, Brasil

</div>

---

## Uma parceria que transforma uma ideia em placa

A **ZAT ELECTRONIC** e a **NextPCB** estão juntas neste projeto para aproximar o projeto eletrônico da fabricação de PCB. Esta placa faz parte de uma família de adaptadores de protoboard criada para resolver um problema cotidiano de makers e educadores: o espaço ocupado pelas placas de desenvolvimento durante a prototipagem.

### O conceito em uma frase

> Um benefício que se entende em segundos: o Pico deixa livre a área central da protoboard.

### Sobre o projeto

O adaptador coloca o Raspberry Pi Pico em pé e leva os 40 pinos de borda a uma barra macho 1×40 a 90°. O módulo encaixa em duas barras fêmeas removíveis, e a placa ocupa somente uma fileira de contatos na protoboard: mais espaço para montar o experimento.

A serigrafia frontal identifica sinais e grupos; o verso traz tabelas de funções UART, I²C, SPI, PWM e ADC, além dos sinais de alimentação e controle. O projeto prioriza leitura em bancada, montagem por furos (PTH) e documentação didática dos pinos.

## Parceria NextPCB e ZAT ELECTRONIC

### Engenharia aberta. Fabricação profissional. Conhecimento compartilhado.

Esta colaboração dá visibilidade ao caminho completo do hardware: **conceito → esquemático → PCB → fabricação → montagem → demonstração**. Os arquivos do projeto estão organizados para que a equipe de marketing e a comunidade técnica possam explorar tanto a solução quanto os detalhes de engenharia.

| O que torna o projeto uma boa história | O que o público pode acompanhar |
|---|---|
| Solução visual e fácil de entender | Da placa renderizada à PCB fabricada |
| Arquivos KiCad e pacote Gerber disponíveis | Leitura do pacote de produção e da serigrafia |
| Montagem 100% por furos (PTH) | Montagem, encaixe do módulo e inserção na protoboard |
| Pinagem e notas técnicas impressas na própria placa | Demonstração prática e dicas de uso seguro |
| Aplicação em educação, makerspaces e prototipagem | Um projeto aberto criado no Brasil |

### Conteúdo editorial da parceria

A história pode ser apresentada em formatos complementares, conforme o calendário combinado entre as equipes:

- **Vídeo principal:** objetivo do adaptador, arquivos de fabricação, placa recebida, montagem e demonstração.
- **Vídeos curtos:** encaixe do módulo, conexão à protoboard e destaques de design.
- **Publicações sociais:** renders, bastidores, detalhes técnicos e chamada para o repositório.
- **Projeto aberto:** arquivos de hardware e instruções acessíveis à comunidade.

> O README documenta a parceria confirmada. Os links de campanha e materiais finais de divulgação poderão ser acrescentados quando publicados.

## Galeria de renders

<div align="center">

<img src="imagem_2.png" alt="Raspberry Pi Pico · RP2040 · 40 pinos montado no adaptador — vista 3D" width="86%"/>

*Vista montada: módulo removível, placa adaptadora e conector de borda a 90°.*

<img src="imagem_3.png" alt="Verso da placa com mapa de funções e identificação dos pinos" width="86%"/>

*Vista do verso: referência de sinais, alimentação e orientações de uso.*

</div>

## Destaques de engenharia

- **Pinagem direta e legível:** pino *n* do conector lateral corresponde ao pino *n* do módulo, conforme a orientação indicada no projeto.
- **Construção acessível:** montagem 100% por furos (PTH) com soquetes para remover e substituir a placa de desenvolvimento.
- **Referência incorporada:** nomes de pinos, GND em destaque e tabelas funcionais na serigrafia.
- **Projeto documentado:** esquemático hierárquico, layout PCB, modelos 3D e revisão registrados no repositório.
- **Pensado para prototipagem:** posicionamento vertical que devolve área de trabalho à protoboard.

## Especificações da PCB

| Parâmetro | Especificação |
|---|---|
| Placa compatível | Raspberry Pi Pico · RP2040 · módulo padrão de 40 pinos |
| Dimensões | 106,68 × 46,26 mm |
| Camadas | 2 · F.Cu e B.Cu |
| Montagem | 100% por furos metalizados (PTH) |
| Conector para protoboard | 1×40 a 90° · passo 2,54 mm |
| Soquetes do módulo | 2 barras fêmeas 1×20 · fileiras a 17,78 mm |
| Estratégia de roteamento | Sinais em uma face, sem vias; zona GND conforme descrito nas notas do projeto |
| Ferramenta CAD | KiCad 10 |
| Revisão documentada | R03 · 13/11/2026 |

## Arquivos para fabricação e projeto

O repositório inclui o projeto KiCad editável, esquemático, PCB, renderizações 3D, modelos STEP e um pacote ZIP de produção. O ZIP contém os arquivos Gerber e de furação preparados para cotação e revisão de fabricação.

| Recurso | Arquivo |
|---|---|
| **Pacote Gerber + furação** | [production/PICO_PROTOBOARD_90__Raspberry_Pi_Pico_em_pé_na_protoboard_R03.zip](production/PICO_PROTOBOARD_90__Raspberry_Pi_Pico_em_pé_na_protoboard_R03.zip) |
| Projeto KiCad | [PICO_RP2040_PROTOBOARD_90.kicad_pro](PICO_RP2040_PROTOBOARD_90.kicad_pro) |
| Placa PCB | [PICO_RP2040_PROTOBOARD_90.kicad_pcb](PICO_RP2040_PROTOBOARD_90.kicad_pcb) |
| Esquemático principal | [PICO_RP2040_PROTOBOARD_90.kicad_sch](PICO_RP2040_PROTOBOARD_90.kicad_sch) |
| Modelos 3D | [packages3D/](packages3D/) |
| Notas de revisão | [LEIA-ME_REVISAO_R03.md](LEIA-ME_REVISAO_R03.md) |

### Fabricação na NextPCB

1. Baixe o ZIP de produção indicado acima.
2. Abra a página de pedido da [NextPCB](https://www.nextpcb.com/) e envie os arquivos Gerber.
3. Confira os parâmetros interpretados pelo sistema — dimensões, número de camadas e demais opções — antes de confirmar o pedido.
4. Consulte a [orientação oficial de pedido de PCB da NextPCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> Antes de fabricar, confira a revisão, visualize os Gerbers e confirme as dimensões e o encaixe com o modelo físico específico da sua placa de desenvolvimento.

## Montagem e uso

A lista de materiais, orientação de encaixe, tabela de pinagem e cuidados elétricos estão nas seções técnicas abaixo. Recomenda-se montar e inspecionar a placa sem alimentação; em seguida, encaixar o módulo na orientação descrita e testar as conexões antes de ligar periféricos.

### Verificações antes da fabricação

As notas R02/R03 registram verificações de esquema e PCB, serigrafia e ERC/DRC. A revisão R03 reorganiza as tabelas do verso e as classes de alimentação. Rode ERC/DRC no KiCad 10 antes de gerar novos arquivos de fabricação.

## Projeto no GitHub

[Abrir o repositório PICO_RP2040_PROTOBOARD_90](https://github.com/zatelectronic/PICO_RP2040_PROTOBOARD_90) · [Canal YouTube](https://youtube.com/@kennethzat) · [Instagram](https://instagram.com/zatelectronic) · [LinkedIn](https://linkedin.com/in/kennethzat)

<details>
<summary><b>English brief for the NextPCB marketing team</b></summary>

This ZAT ELECTRONIC and NextPCB partner project adapts the 40-pin Raspberry Pi Pico for upright breadboard use. A removable socket and 1×40 right-angle header expose all edge pins while freeing the central breadboard area. Printed tables identify UART, I²C, SPI, PWM, ADC, power, and control signals. KiCad source, 3D renders, revision notes, and Gerber/drill production files are included. Campaign story: a recognizable educational platform transformed into a practical, solderable maker tool.

</details>

## Navegação

- [Funcionalidades e dados da placa](#funcionalidades)
- [Pinagem completa](#pinagem-da-barra-j1-vista-de-cima-da-esquerda-para-a-direita)
- [Montagem e cuidados elétricos](#montagem)
- [Lista de materiais](#lista-de-materiais)
- [Esquemático e arquivos](#esquem%C3%A1tico-kicad-10)
- [Galeria de renders](#galeria-de-renders)
- [NextPCB × ZAT ELECTRONIC](#parceria-nextpcb-e-zat-electronic)

---
## Funcionalidades
- ✅ **Pico padrão** (RP2040) removível, em 2 barras fêmea 1×20
- ✅ **Barra 1×40 90°** na borda: **pino n da barra = pino n do Pico** (1 → 40 da esquerda para a direita, vista de cima)
- ✅ Nome de cada pino na serigrafia (frente), **GND destacados em caixa** e **grupos de pinos** (GPIO · RST · ADC · ENERGIA)
- ✅ **Verso didático com tabelas de traços** (letra 1,0 mm): funções de cada GPIO (UART · I2C · SPI · PWM), tabela de alimentação/controle (VBUS, VSYS, 3V3, 3V3_EN, ADC_VREF, RUN), quadro de atenção 3,3 V e lista dos GND
- ✅ Cantos arredondados (r = 1 mm)
- ✅ Roteamento numa camada só, **sem via**, sem cruzamentos; GND sólido no verso
- ✅ VBUS, VSYS, 3V3 e GND com trilha de 0,6 mm; sinais 0,3 mm
- ✅ 100% THT · 2 camadas · **106,68 × 46,26 mm**

## Pinagem da barra J1 (vista de cima, da esquerda para a direita)

| J1 | Sinal | J1 | Sinal | J1 | Sinal | J1 | Sinal |
|---|---|---|---|---|---|---|---|
| 1 | GP0 | 11 | GP8 | 21 | GP16 | 31 | GP26_A0 |
| 2 | GP1 | 12 | GP9 | 22 | GP17 | 32 | GP27_A1 |
| 3 | GND | 13 | GND | 23 | GND | 33 | GND (AGND) |
| 4 | GP2 | 14 | GP10 | 24 | GP18 | 34 | GP28_A2 |
| 5 | GP3 | 15 | GP11 | 25 | GP19 | 35 | ADC_VREF |
| 6 | GP4 | 16 | GP12 | 26 | GP20 | 36 | 3V3 |
| 7 | GP5 | 17 | GP13 | 27 | GP21 | 37 | 3V3_EN |
| 8 | GND | 18 | GND | 28 | GND | 38 | GND |
| 9 | GP6 | 19 | GP14 | 29 | GP22 | 39 | VSYS |
| 10 | GP7 | 20 | GP15 | 30 | RUN | 40 | VBUS |

> Os 3 pinos de debug (SWCLK · GND · SWDIO) não passam pela placa: solde direto no Pico.

## Verso da placa (tabela de funções)

Como ler a tabela: na coluna UART, `0 TX` = UART0 TX; na coluna I2C, `1 SDA` = I2C1 SDA; na coluna PWM, `4A` = slice 4, canal A. ADC: GP26 = ADC0, GP27 = ADC1, GP28 = ADC2.

Cada GPIO usa **uma** função por vez (o RP2040 escolhe pelo *function select*). Ex.: GP4 pode ser `UART1 TX`, `I2C0 SDA`, `SPI0 RX` ou `PWM2 A`.

## Montagem
1. Solde as barras macho no Pico (se ainda não tiver).
2. Solde as **2 barras fêmea 1×20** nos furos do Pico (fileiras a 17,78 mm).
3. Solde a **barra 1×40 90°**: corpo plástico deitado sobre a placa, pinos saindo pela borda de baixo.
4. Encaixe o Pico (USB para a esquerda, pino 1 = GP0 no quadrado) e espete a placa em pé na protoboard.

## Cuidados
- Lógica **3,3 V** direto do RP2040, sem proteção: não ligue 5 V nos GPIO.
- **VBUS** = 5 V do USB. Alimentação externa entra por **VSYS** (não injete tensão em VBUS com o USB ligado).

## Lista de materiais
| Ref. | Qtd | Item | Footprint |
|---|---|---|---|
| U1 | 1 | Raspberry Pi Pico (RP2040) com barras macho | ZAT_Board_RaspberryPi:RASPBERRY_PI_PICO_H |
| — | 2 | Barra fêmea 1×20 passo 2,54 mm (encaixe do Pico) | nos furos do U1 |
| J1 | 1 | Barra de pinos macho 1×40 90° passo 2,54 mm | ZAT_Connector:PinHeader_1x40_P2.54mm_Horizontal_EdgeMount |

## Esquemático (KiCad 10)
| Pág. | Folha | Conteúdo |
|---|---|---|
| 1 | Capa (A2) | blocos, pinagem colorida da barra, vista da placa |
| 2 | PICO | U1 + global labels dos 40 pinos + **função de cada pino ao lado do label** + legenda de cores |
| 3 | BARRA_90 | J1 1×40 90° com a função de cada pino |

## Arquivos
- `PICO_RP2040_PROTOBOARD_90.kicad_pro` — projeto KiCad 10 (bibliotecas globais KiCad + ZAT, sem pasta lib)
- `Zat_TitleBlock.kicad_wks` — moldura Zat Electronic

## Licença / autor
Projeto **Zat Electronic** — Kenneth Zat · Osasco/SP · hardware aberto.

*Revisão R03 — 2026-11-13 — KiCad 10.*
