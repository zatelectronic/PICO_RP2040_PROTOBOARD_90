<div align="center">

<img src="imagem_1.png" alt="RASPBERRY PI PICO PROTOBOARD 90° — render 3D" width="920"/>

# RASPBERRY PI PICO PROTOBOARD 90°

### Raspberry Pi Pico de 40 pinos em pé na protoboard

**40 pinos acessíveis · módulo removível · mais espaço para prototipar**

[![KiCad 10](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB de 2 camadas](https://img.shields.io/badge/PCB-2%20camadas-426FB6)](#dados-da-pcb)
[![Montagem PTH](https://img.shields.io/badge/Montagem-PTH-blueviolet)](#lista-de-materiais)
[![Parceria NextPCB](https://img.shields.io/badge/Fabricado%20em-parceria%20com%20NextPCB-e53935)](#parceria-nextpcb)

**Projeto de Kenneth Zat (KennethZat) · ZAT ELECTRONIC · Osasco, Brasil**

</div>

---

## Índice

- [Visão geral](#vis%C3%A3o-geral)
- [Parceria NextPCB](#parceria-nextpcb)
- [Renders 3D](#renders-3d)
- [Dados da PCB](#dados-da-pcb)
- [Funcionalidades](#funcionalidades)
- [Pinagem da barra J1](#pinagem-da-barra-j1-vista-de-cima-da-esquerda-para-a-direita)
- [Verso da placa](#verso-da-placa)
- [Montagem](#montagem)
- [Cuidados elétricos e compatibilidade](#cuidados-el%C3%A9tricos-e-compatibilidade)
- [Lista de materiais](#lista-de-materiais)
- [Esquemático e arquivos](#esquem%C3%A1tico-kicad-10)
- [Fabricar na NextPCB](#fabricar-na-nextpcb)
- [Revisões e verificações](#revis%C3%B5es-e-verifica%C3%A7%C3%B5es)
- [Autor e termos de uso](#autor-e-termos-de-uso)

---

## Visão geral

O adaptador sustenta o Raspberry Pi Pico na vertical e apresenta seus 40 pinos de borda em uma barra macho 1×40 a 90°. O Pico encaixa em duas barras fêmeas removíveis. Na protoboard, a montagem ocupa somente uma fileira de contatos, liberando o centro para o experimento.

A serigrafia frontal identifica os sinais e os grupos de pinos; no verso, tabelas organizam UART, I²C, SPI, PWM, ADC e alimentação/controle. As tabelas foram ajustadas para leitura prática, e a montagem through-hole é adequada a oficinas e aprendizagem de soldagem.

### Para que serve

- Desenvolver protótipos com acesso fácil aos sinais do módulo.
- Montar sensores, displays e circuitos auxiliares sem cobrir o centro da protoboard.
- Usar a placa de desenvolvimento de forma removível, sem soldá-la diretamente ao adaptador.
- Consultar a pinagem durante a montagem sem depender de uma folha separada.

## Parceria NextPCB

Este projeto foi desenvolvido por **Kenneth Zat (KennethZat), da ZAT ELECTRONIC, em colaboração com a [NextPCB](https://www.nextpcb.com/)**. A PCB apresentada neste projeto foi fabricada pela NextPCB. A parceria conecta o projeto eletrônico à fabricação da placa e torna possível compartilhar com a comunidade o processo e os arquivos de hardware.

Agradeço à equipe da **NextPCB** pelo apoio ao projeto e por contribuir para que esta solução chegue a makers, estudantes, professores e entusiastas de eletrônica. 🇧🇷🤝🌏

## Renders 3D

<div align="center">

<img src="imagem_2.png" alt="Vista 3D montada de RASPBERRY PI PICO PROTOBOARD 90°" width="84%"/>

*Vista montada: módulo encaixado no adaptador e conector lateral para a protoboard.*

<img src="imagem_3.png" alt="Verso de RASPBERRY PI PICO PROTOBOARD 90° com guia de pinos" width="84%"/>

*Verso da placa: identificação e consulta das funções dos pinos.*

</div>

## Dados da PCB

| Parâmetro | Especificação |
|---|---|
| Módulo compatível | Raspberry Pi Pico · RP2040 · módulo padrão de 40 pinos |
| Dimensões | 106,68 × 46,26 mm |
| Camadas | 2 · F.Cu e B.Cu |
| Montagem | 100% por furos metalizados (PTH/THT) |
| Header da protoboard | 1×40 a 90° · passo 2,54 mm |
| Soquetes do módulo | 2 barras fêmeas 1×20 · fileiras a 17,78 mm |
| Roteamento | Sinais em uma face, sem vias; zona(s) GND conforme especificação da revisão |
| Ferramenta CAD | KiCad 10 |
| Revisão atual | R03 · 13/11/2026 |

> **Lógica de 3,3 V:** os GPIO do RP2040 não toleram 5 V. VBUS é a linha de 5 V do USB; não injete tensão em VBUS com o USB conectado. Para alimentação externa, use VSYS dentro da faixa permitida para o Pico.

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

## Verso da placa

(tabela de funções)

Como ler a tabela: na coluna UART, `0 TX` = UART0 TX; na coluna I2C, `1 SDA` = I2C1 SDA; na coluna PWM, `4A` = slice 4, canal A. ADC: GP26 = ADC0, GP27 = ADC1, GP28 = ADC2.

Cada GPIO usa **uma** função por vez (o RP2040 escolhe pelo *function select*). Ex.: GP4 pode ser `UART1 TX`, `I2C0 SDA`, `SPI0 RX` ou `PWM2 A`.

## Montagem

e uso

A lista de materiais, orientação de encaixe, tabela de pinagem e cuidados elétricos estão nas seções técnicas abaixo. Recomenda-se montar e inspecionar a placa sem alimentação; em seguida, encaixar o módulo na orientação descrita e testar as conexões antes de ligar periféricos.

### Verificações antes da fabricação

As notas R02/R03 registram verificações de esquema e PCB, serigrafia e ERC/DRC. A revisão R03 reorganiza as tabelas do verso e as classes de alimentação. Rode ERC/DRC no KiCad 10 antes de gerar novos arquivos de fabricação.

## Cuidados elétricos e compatibilidade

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

## Arquivos do projeto

| Recurso | Arquivo |
|---|---|
| **Pacote Gerber + furação** | [`production/PICO_PROTOBOARD_90__Raspberry_Pi_Pico_em_pé_na_protoboard_R03.zip`](production/PICO_PROTOBOARD_90__Raspberry_Pi_Pico_em_pé_na_protoboard_R03.zip) |
| Projeto KiCad | [`PICO_RP2040_PROTOBOARD_90.kicad_pro`](PICO_RP2040_PROTOBOARD_90.kicad_pro) |
| PCB | [`PICO_RP2040_PROTOBOARD_90.kicad_pcb`](PICO_RP2040_PROTOBOARD_90.kicad_pcb) |
| Esquemático principal | [`PICO_RP2040_PROTOBOARD_90.kicad_sch`](PICO_RP2040_PROTOBOARD_90.kicad_sch) |
| Renders e imagens | [`imagem_1.png`](imagem_1.png), [`imagem_2.png`](imagem_2.png), [`imagem_3.png`](imagem_3.png) |
| Modelos 3D | pasta [`packages3D/`](packages3D/) |
| Notas de revisão | [LEIA-ME_REVISAO_R02.md](LEIA-ME_REVISAO_R02.md) · [LEIA-ME_REVISAO_R03.md](LEIA-ME_REVISAO_R03.md) |

> O projeto utiliza KiCad 10 e bibliotecas padrão do KiCad junto a bibliotecas ZAT. Em outro computador, configure as bibliotecas ZAT referenciadas no projeto para visualizar e editar todos os símbolos, footprints e modelos corretamente.

## Fabricar na NextPCB

O pacote ZIP acima contém camadas Gerber e arquivos de furação PTH/NPTH. Para solicitar a fabricação:

1. Baixe o ZIP da revisão indicada e envie os arquivos Gerber na página de pedido da [NextPCB](https://www.nextpcb.com/).
2. Confira dimensões, número de camadas, contorno e arquivos de furação no visualizador antes de confirmar as opções do pedido.
3. Consulte as instruções oficiais da NextPCB: [como fazer um pedido de PCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> Este repositório é a referência para a revisão indicada. Se editar a PCB no KiCad, gere novamente os Gerbers e a furação a partir dos arquivos atualizados e inspecione o resultado antes de encomendar.

## Revisões e verificações

As notas R02 e R03 registram as revisões didáticas do projeto. R03 reorganiza as tabelas funcionais e as classes de alimentação. As notas de revisão detalham as verificações realizadas; recomenda-se reexecutar ERC e DRC no KiCad 10 antes de gerar novos arquivos.

## Autor e termos de uso

Projeto de Kenneth Zat (KennethZat) · ZAT ELECTRONIC · Osasco, Brasil · [GitHub: ZAT ELECTRONIC](https://github.com/zatelectronic) · [YouTube: @kennethzat](https://youtube.com/@kennethzat) · [Instagram: @zatelectronic](https://instagram.com/zatelectronic) · [LinkedIn: Kenneth Zat](https://linkedin.com/in/kennethzat)

O repositório disponibiliza os arquivos do projeto para consulta. Esta revisão não inclui um arquivo `LICENSE`; consulte o autor sobre os termos de redistribuição e fabricação de derivados.
