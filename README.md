<!--
  RASPBERRY PI PICO PROTOBOARD 90° · Edição ZAT ELECTRONIC × NextPCB
  Projeto de Kenneth Zat · ZAT ELECTRONIC · Osasco/SP, Brasil
-->

<div align="center">

<img src="assets/banner.svg" alt="RASPBERRY PI PICO PROTOBOARD 90° · ZAT ELECTRONIC × NextPCB" width="100%"/>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nextpcb-logo-dark.svg">
  <img src="assets/nextpcb-logo-light.svg" alt="NextPCB" height="46">
</picture>

### 🤝 Edição oficial **ZAT ELECTRONIC × [NextPCB](https://www.nextpcb.com/)**

**O Raspberry Pi Pico em pé na protoboard: 40 pinos numa única fileira, a protoboard inteira livre e o mapa dos GPIO impresso no verso.** 🚀

[![KiCad 10](https://img.shields.io/badge/KiCad-10-314CB0?style=for-the-badge&logo=kicad&logoColor=white)](https://www.kicad.org/)
[![NextPCB](https://img.shields.io/badge/Parceria-NextPCB-CC0000?style=for-the-badge)](#-parceria-zat-electronic--nextpcb)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-2ea44f?style=for-the-badge&logo=opensourcehardware&logoColor=white)](https://www.oshwa.org/)
[![Made in Brazil](https://img.shields.io/badge/Made%20in-Brazil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b?style=for-the-badge)](#-sobre-o-autor)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-CERN--OHL--S--2.0-0033A0?style=for-the-badge)](LICENSE)

[![Pinos](https://img.shields.io/badge/%F0%9F%93%8D%20Pinos-40-0ea5e9)](#-pinagem-da-barra-j1)
[![Camadas](https://img.shields.io/badge/%F0%9F%A7%B1%20Camadas-2-426FB6)](#-dados-da-pcb)
[![Vias](https://img.shields.io/badge/%F0%9F%95%B3%EF%B8%8F%20Vias-0-success)](#-dados-da-pcb)
[![Montagem](https://img.shields.io/badge/%F0%9F%94%A9%20Montagem-100%25%20THT-blueviolet)](#-lista-de-materiais)
[![Gerber](https://img.shields.io/badge/%F0%9F%93%A6%20Gerber-pronto-orange)](production/)
[![Revisão](https://img.shields.io/badge/%F0%9F%8F%B7%EF%B8%8F%20Revis%C3%A3o-R03%20%C2%B7%20Edi%C3%A7%C3%A3o%20NextPCB-black)](#-histórico)

</div>

<img src="assets/divisor.svg" width="100%" alt=""/>

<div align="center">

<img src="imagem_1.png" alt="RASPBERRY PI PICO PROTOBOARD 90° — vista superior em 3D" width="92%"/>

<sub>🖼️ Render 3D no KiCad 10 · logos ZAT ELECTRONIC e NextPCB na serigrafia</sub>

</div>

<img src="assets/divisor.svg" width="100%" alt=""/>

## 📋 Índice

<table>
<tr>
<td valign="top">

- 🤝 [Parceria ZAT × NextPCB](#-parceria-zat-electronic--nextpcb)
- ⚡ [Em 10 segundos](#-em-10-segundos)
- 🧩 [A série Protoboard 90°](#-a-série-protoboard-90)
- ✨ [Destaques](#-destaques)
- 🖼️ [Galeria 3D](#️-galeria-3d)
- 🔌 [Como funciona](#-como-funciona)

</td>
<td valign="top">

- 📐 [Dados da PCB](#-dados-da-pcb)
- 📍 [Pinagem da barra J1](#-pinagem-da-barra-j1)
- 🔍 [O verso que ensina](#-o-verso-que-ensina)
- 🛠️ [Montagem](#️-montagem)
- ⚠️ [Cuidados elétricos](#️-cuidados-elétricos)
- 🧾 [Lista de materiais](#-lista-de-materiais)

</td>
<td valign="top">

- 📦 [Arquivos de produção](#-arquivos-de-produção)
- 🏭 [Fabricar na NextPCB](#-fabricar-na-nextpcb)
- 🗂️ [Esquemático e repositório](#️-esquemático-e-repositório)
- 📅 [Histórico](#-histórico)
- 🌎 [English](#-english)
- 📜 [Licença](#-licença)
- 💡 [Sobre o autor](#-sobre-o-autor)

</td>
</tr>
</table>

---

## 🤝 Parceria ZAT ELECTRONIC × NextPCB

<div align="center">

<table>
<tr>
<td align="center" width="45%"><h2>⚡ ZAT ELECTRONIC</h2>Projeto, esquemático, layout e documentação<br/>Osasco/SP · Brasil 🇧🇷</td>
<td align="center" width="10%"><h1>×</h1></td>
<td align="center" width="45%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nextpcb-logo-dark.svg">
  <img src="assets/nextpcb-logo-light.svg" alt="NextPCB" width="240">
</picture>
<br/>Fabricação das placas<br/>Shenzhen · China 🇨🇳</td>
</tr>
</table>

**Do esquemático no KiCad à placa em pé na protoboard, com fabricação NextPCB.** 🏭✨

</div>

A **ZAT ELECTRONIC** tem o orgulho de apresentar a parceria com a **[NextPCB](https://www.nextpcb.com/)**, fabricante de PCB e PCBA com sede em Shenzhen, para a série **Protoboard 90°**. As três placas da série ganharam uma **edição especial com o logo da NextPCB na serigrafia**, ao lado do logo da ZAT, e os protótipos serão fabricados pela NextPCB.

Todo o caminho será mostrado em público, do arquivo Gerber saindo do KiCad até a placa funcionando na bancada. E como o projeto é aberto, **qualquer maker pode fabricar a mesma placa** com os arquivos deste repositório.

<table>
<tr>
<td width="50%" valign="top">

### 🏭 Por que a NextPCB?

- 🧱 **De 1 a 32 camadas**, com HDI de 1 a 3 ordens
- 🔬 Trilha/espaço de até **3/3 mil** nas camadas externas e furo mecânico de **0,15 mm**
- 🌀 PCB **rígida, flexível, rígido-flexível e de alumínio**
- 🔧 **PCB e montagem (PCBA)** no mesmo lugar
- 📜 Certificações **ISO 9001:2015, UL, RoHS e IPC-A-600**
- 📎 Capacidades completas: [PCB](https://www.nextpcb.com/pcb-capabilities) · [avançadas](https://www.nextpcb.com/advanced-pcb-manufacturing-capabilities)

</td>
<td width="50%" valign="top">

### 📣 O que a parceria entrega

- 🖨️ **Logo da NextPCB na serigrafia** das 3 placas da série
- 💼 **Posts no LinkedIn** de cada placa: projeto, placas nuas, montadas e em uso
- 🐙 **Projeto completo e aberto** no GitHub, com agradecimento à NextPCB
- 📸 Instagram [@ZATELECTRONIC](https://instagram.com/zatelectronic) e ▶️ YouTube [@kennethzat](https://youtube.com/@kennethzat)
- 🛰️ Hackaday.io / Hackster, quando fizer sentido
- 🎓 Conteúdo útil para makers, estudantes e professores

</td>
</tr>
</table>

### 🎬 Conteúdo da parceria

| Plataforma | Conteúdo | Status |
|:--|:--|:-:|
| 🐙 GitHub — [zatelectronic](https://github.com/zatelectronic) | Projeto completo: KiCad, Gerber, renders e documentação | ✅ Publicado |
| 💼 LinkedIn — [kennethzat](https://linkedin.com/in/kennethzat) | 1️⃣ Projeto no KiCad → 2️⃣ placas nuas → 3️⃣ placas montadas → 4️⃣ em uso na protoboard | 🔜 Em breve |
| 📸 Instagram — [@ZATELECTRONIC](https://instagram.com/zatelectronic) | Reels e fotos da série | 🔜 Em breve |
| ▶️ YouTube — [@kennethzat](https://youtube.com/@kennethzat) | Vídeos curtos da montagem e do uso | 🔜 Em breve |

> [!TIP]
> 🔗 **Quer a sua?** O passo a passo para fabricar esta placa na NextPCB está em [Fabricar na NextPCB](#-fabricar-na-nextpcb).

### 🙏 Agradecimento

Meu muito obrigado à **NextPCB** e à equipe de Marketing e Operações pelo apoio à série Protoboard 90° e pela confiança no trabalho da ZAT ELECTRONIC. Parcerias assim levam a fabricação profissional de PCB a mais makers, estudantes e professores, e fazem projetos abertos como este chegarem mais longe. 🇧🇷🤝🌏

---

## ⚡ Em 10 segundos

<table>
<tr>
<th width="50%">😩 Sem o adaptador</th>
<th width="50%">😎 Com o PROTOBOARD 90°</th>
</tr>
<tr>
<td valign="top">

- O Pico na protoboard ocupa o centro dela, deixa poucos furos livres de cada lado e esconde a pinagem, que fica impressa só no verso dele.
- A pinagem fica numa folha à parte ou no verso da placa de desenvolvimento.
- Para tirar a placa da protoboard, os fios saem junto.

</td>
<td valign="top">

- O Raspberry Pi Pico fica **em pé** e usa **uma única fileira** de furos.
- O resto da protoboard fica **livre** para sensores, displays e jumpers.
- A **pinagem está impressa** na frente e o **mapa dos GPIO**, no verso.
- O Pico é **removível**: tire, troque e encaixe de novo.

</td>
</tr>
</table>

---

## 🧩 A série Protoboard 90°

Três placas, uma ideia: deixar as placas de desenvolvimento mais usadas pelos makers **em pé na protoboard**. Todas no KiCad 10, todas abertas, todas na edição **ZAT ELECTRONIC × NextPCB**.

<table>
<tr>
<td align="center" width="33%"><a href="https://github.com/zatelectronic/ESP32_DEVKIT_V1_PROTOBOARD_90"><img src="https://raw.githubusercontent.com/zatelectronic/ESP32_DEVKIT_V1_PROTOBOARD_90/main/imagem_1.png" width="260" alt="ESP32 DevKit V1"/></a><br/><b>ESP32 DevKit V1</b><br/>30 pinos · ESP32-WROOM-32<br/>93,22 × 51,97 mm<br/><a href="https://github.com/zatelectronic/ESP32_DEVKIT_V1_PROTOBOARD_90">🔗 ver projeto</a></td>
<td align="center" width="33%"><a href="https://github.com/zatelectronic/ESP32_S3_DEVKITC_PROTOBOARD_90"><img src="https://raw.githubusercontent.com/zatelectronic/ESP32_S3_DEVKITC_PROTOBOARD_90/main/imagem_1.png" width="260" alt="ESP32-S3-DevKitC-1"/></a><br/><b>ESP32-S3-DevKitC-1</b><br/>44 pinos · ESP32-S3-WROOM-1<br/>130,47 × 51,97 mm<br/><a href="https://github.com/zatelectronic/ESP32_S3_DEVKITC_PROTOBOARD_90">🔗 ver projeto</a></td>
<td align="center" width="33%"><a href="#"><img src="imagem_1.png" width="260" alt="Raspberry Pi Pico"/></a><br/><b>Raspberry Pi Pico</b><br/>40 pinos · RP2040<br/>106,68 × 46,26 mm<br/>👉 <b>você está aqui</b></td>
</tr>
</table>

---

## ✨ Destaques

<table>
<tr>
<td width="33%" valign="top">

### 🧲 Pico removível
O Pico encaixa em 2 barras fêmea 1×20: troque de placa quando quiser.

</td>
<td width="33%" valign="top">

### 📍 Pino n = pino n
Pino 1 da barra = pino 1 do Pico (GP0), de 1 a 40 da esquerda para a direita (vista de cima).

</td>
<td width="33%" valign="top">

### 🗺️ Verso que ensina
Funções de cada GPIO (UART · I2C · SPI · PWM · ADC) em tabelas com letra de 1,0 mm.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🔋 Energia explicada
Tabela de VBUS, VSYS, 3V3, 3V3_EN, ADC_VREF e RUN impressa no verso.

</td>
<td width="33%" valign="top">

### 🏷️ Frente legível
Nome de cada pino na serigrafia e os 8 GND destacados em caixa.

</td>
<td width="33%" valign="top">

### ⚡ Trilhas de potência
VBUS, VSYS, 3V3 e GND com 0,6 mm (net class POWER); sinais com 0,3 mm.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🧵 Roteamento limpo
Todos os sinais numa face só, sem vias e sem cruzamentos.

</td>
<td width="33%" valign="top">

### 📐 Compacta
106,68 × 46,26 mm com cantos arredondados (r = 1 mm).

</td>
<td width="33%" valign="top">

### 🤝 Edição NextPCB
Logos ZAT ELECTRONIC e NextPCB lado a lado na serigrafia.

</td>
</tr>
</table>

---

## 🖼️ Galeria 3D

<div align="center">

<img src="imagem_2.png" alt="Vista isométrica de RASPBERRY PI PICO PROTOBOARD 90°" width="92%"/>

*🔭 Vista isométrica: o Raspberry Pi Pico encaixado e a barra 90° pronta para a protoboard*


</div>

---

## 🔌 Como funciona

```mermaid
flowchart LR
    A["🔌 Raspberry Pi Pico<br/>40 pinos"] -->|"🧲 2 barras fêmea 1×20"| B["🟥 Placa adaptadora<br/>ZAT × NextPCB"]
    B -->|"🧵 trilhas 0,3 / 0,6 mm<br/>sem vias"| C["📍 Barra 1×40 a 90°"]
    C -->|"1 fileira"| D["🧪 Protoboard livre<br/>para o seu circuito"]
```

Cada pino do Raspberry Pi Pico segue por uma trilha até o pino de mesmo número na barra 90°: **pino n da barra = pino n do Pico**. A placa fica em pé, presa pela própria barra.

---

## 📐 Dados da PCB

<div align="center">

| 📍 **40** | 📏 **1** | 🕳️ **0** | 🧱 **2** | 🧵 **98** |
|:-:|:-:|:-:|:-:|:-:|
| pinos na barra | fileira na protoboard | vias | camadas | segmentos de trilha |

</div>

| Parâmetro | Especificação |
|:--|:--|
| 🧠 **Placa compatível** | Raspberry Pi Pico · RP2040 · 40 pinos |
| 📏 **Dimensões** | 106,68 × 46,26 mm · cantos arredondados r = 1 mm |
| 🧱 **Camadas** | 2 (`F.Cu` e `B.Cu`) · FR-4 · 1,6 mm |
| 🧵 **Trilhas** | 98 segmentos, todos na face superior: 79 × 0,3 mm (sinais) + 19 × 0,6 mm (VBUS, VSYS, 3V3 e GND) |
| 🕳️ **Vias** | Nenhuma · sem cruzamentos |
| 🟩 **Plano de terra** | Zona de GND nas duas faces (folga 0,254 mm) |
| 🔩 **Pads** | 80 PTH |
| 🎯 **Furação** | 80 × Ø 1,0 mm (PTH) |
| 🧲 **Encaixe da placa** | 2 barras fêmea 1×20 · fileiras a 17,78 mm |
| 📍 **Barra da protoboard** | 1×40 a 90° · passo 2,54 mm |
| 🖨️ **Serigrafia** | Nomes dos pinos na frente + mapa dos GPIO no verso · logos ZAT ELECTRONIC, NextPCB (Completo 32,2 × 6 mm), KiCad e OSHW |
| 🛠️ **Ferramenta** | KiCad 10 · bibliotecas globais ZAT |
| 🏭 **Fabricação** | [NextPCB](https://www.nextpcb.com/) |

---

## 📍 Pinagem da barra J1

<sub>Vista de cima, da esquerda para a direita · 🔴 alimentação · ⚫ terra · 🟠 controle</sub>

| J1 | Sinal | J1 | Sinal | J1 | Sinal | J1 | Sinal |
|:-:|---|:-:|---|:-:|---|:-:|---|
| 1 | GP0 | 11 | GP8 | 21 | GP16 | 31 | GP26_A0 |
| 2 | GP1 | 12 | GP9 | 22 | GP17 | 32 | GP27_A1 |
| 3 | ⚫ **GND** | 13 | ⚫ **GND** | 23 | ⚫ **GND** | 33 | ⚫ **GND (AGND)** |
| 4 | GP2 | 14 | GP10 | 24 | GP18 | 34 | GP28_A2 |
| 5 | GP3 | 15 | GP11 | 25 | GP19 | 35 | ADC_VREF |
| 6 | GP4 | 16 | GP12 | 26 | GP20 | 36 | 🔴 **3V3** |
| 7 | GP5 | 17 | GP13 | 27 | GP21 | 37 | 🟠 **3V3_EN** |
| 8 | ⚫ **GND** | 18 | ⚫ **GND** | 28 | ⚫ **GND** | 38 | ⚫ **GND** |
| 9 | GP6 | 19 | GP14 | 29 | GP22 | 39 | 🔴 **VSYS** |
| 10 | GP7 | 20 | GP15 | 30 | 🟠 **RUN** | 40 | 🔴 **VBUS** |

> [!NOTE]
> Os 3 pinos de debug (SWCLK · GND · SWDIO) não passam pela placa: solde direto no Pico.

---

## 🔍 O verso que ensina

<div align="center">
<img src="imagem_3.png" alt="Verso com o mapa dos GPIO" width="92%"/>

<sub>🔍 O mapa dos GPIO vira um cartão de referência na bancada</sub>
</div>

Tabela de funções de cada GPIO (UART · I2C · SPI · PWM · ADC) em 2 blocos com letra de 1,0 mm, tabela de alimentação/controle (VBUS, VSYS, 3V3, 3V3_EN, ADC_VREF, RUN), quadro de atenção 3,3 V e lista dos GND.

<details>
<summary>📖 <b>Como ler o verso</b></summary>

<br/>

Na coluna UART, `0 TX` = UART0 TX · na coluna I2C, `1 SDA` = I2C1 SDA · na coluna PWM, `4A` = slice 4, canal A · ADC: GP26 = ADC0, GP27 = ADC1, GP28 = ADC2. Cada GPIO usa **uma** função por vez (o RP2040 escolhe pelo *function select*). Ex.: GP4 pode ser `UART1 TX`, `I2C0 SDA`, `SPI0 RX` ou `PWM2 A`.

</details>

---

## 🛠️ Montagem

1. Solde as barras macho no Pico (se ainda não tiver).
2. Solde as **2 barras fêmea 1×20** nos furos do Pico (fileiras a 17,78 mm).
3. Solde a **barra 1×40 90°**: corpo plástico deitado sobre a placa, pinos saindo pela borda de baixo.
4. Encaixe o Pico (USB para a esquerda, pino 1 = GP0 no pad quadrado) e espete a placa em pé na protoboard. 🎉

---

## ⚠️ Cuidados elétricos

> [!CAUTION]
> Lógica **3,3 V** direto do RP2040, sem proteção: **não ligue 5 V nos GPIO**.

> [!WARNING]
> **VBUS** = 5 V do USB. Alimentação externa entra por **VSYS**: não injete tensão em VBUS com o USB ligado.

> [!NOTE]
> Os pinos de debug SWD (SWCLK · GND · SWDIO) não passam pela placa.

---

## 🧾 Lista de materiais

| Ref. | Qtd | Item | Footprint |
|:-:|:-:|---|---|
| U1 | 1 | Raspberry Pi Pico (RP2040) com barras macho | `ZAT_Board_RaspberryPi:RASPBERRY_PI_PICO_H` |
| — | 2 | Barra fêmea 1×20, passo 2,54 mm (encaixe do Pico) | nos furos do U1 |
| J1 | 1 | Barra de pinos macho 1×40 90°, passo 2,54 mm | `ZAT_Connector:PinHeader_1x40_P2.54mm_Horizontal_EdgeMount` |

> 🧰 Para soldar: só **2 barras fêmea e 1 barra 90°**, todas THT. Ótimo para quem está aprendendo a soldar.

---

## 📦 Arquivos de produção

Tudo o que é preciso para fabricar está na pasta [`production/`](production/):

| Arquivo | O que é |
|:--|:--|
| 📦 [`PICO_PROTOBOARD_90__Raspberry_Pi_Pico_em_pé_na_protoboard_R03.zip`](production/PICO_PROTOBOARD_90__Raspberry_Pi_Pico_em_pé_na_protoboard_R03.zip) | **Gerber RS-274X + furação Excellon**, gerados no KiCad 10 com o [Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit) |

<details>
<summary>🗂️ <b>Conteúdo do pacote Gerber</b></summary>

<br/>

| Arquivo | Camada |
|:--|:--|
| `-F_Cu.gtl` / `-B_Cu.gbl` | Cobre superior / inferior |
| `-F_Mask.gts` / `-B_Mask.gbs` | Máscara de solda superior / inferior |
| `-F_Silkscreen.gto` / `-B_Silkscreen.gbo` | Serigrafia superior (com os logos) / inferior (mapa dos GPIO) |
| `-F_Paste.gtp` / `-B_Paste.gbp` | Pasta de solda (vazias: não há SMD) |
| `-Edge_Cuts.gm1` | Contorno da placa |
| `-PTH.drl` / `-NPTH.drl` | Furação metalizada / não metalizada |
| `-PTH-drl_map.gbr` / `-NPTH-drl_map.gbr` | Mapas de furação |

</details>

---

## 🏭 Fabricar na NextPCB

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nextpcb-logo-dark.svg">
  <img src="assets/nextpcb-logo-light.svg" alt="NextPCB" height="40">
</picture>

</div>

**1️⃣ Pegue os arquivos**

- Baixe o `.zip` de [`production/`](production/) ou gere de novo no KiCad 10: **DRC** → **Arquivo → Fabricação → Gerber** + **arquivos de furação** → compacte em `.zip`.

**2️⃣ Faça a cotação**

- Acesse **[nextpcb.com](https://www.nextpcb.com/)**, envie o `.zip` e confira as opções:

| Opção | Valor para este projeto |
|:--|:--|
| Material | FR-4 |
| Camadas | 2 |
| Dimensões | 106,68 × 46,26 mm (lidas do Gerber) |
| Espessura | 1,6 mm |
| Cor da máscara | à sua escolha 🎨 |
| Acabamento | HASL (padrão) ou ENIG |
| Montagem | Não: são só 3 barras de pinos THT, montagem manual |

**3️⃣ Confira e peça**

- Use o visualizador de Gerber para conferir as camadas, a serigrafia e o contorno.
- Guia oficial da NextPCB: [como fazer um pedido de PCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> [!IMPORTANT]
> Se você editar a PCB, rode **ERC** e **DRC** no KiCad 10 e gere de novo os Gerbers e a furação antes de pedir.

---

## 🗂️ Esquemático e repositório

| Pág. | Folha | Conteúdo |
|:-:|:--|:--|
| 1 | 📘 Capa (A2) | Blocos, pinagem colorida da barra e vista da placa |
| 2 | 🧠 PICO | U1 + global labels dos 40 pinos + função de cada pino ao lado do label + legenda |
| 3 | 📍 BARRA_90 | J1 1×40 a 90° com a função de cada pino |

```text
PICO_RP2040_PROTOBOARD_90/
├── 🧩 PICO_RP2040_PROTOBOARD_90.kicad_pro    # projeto KiCad 10
├── 📘 PICO_RP2040_PROTOBOARD_90.kicad_sch    # esquemático: capa A2 (folha raiz)
├── 🧠 PICO.kicad_sch                    # folha 2: Raspberry Pi Pico
├── 📍 BARRA_90.kicad_sch                # folha 3: barra 90°
├── 🟥 PICO_RP2040_PROTOBOARD_90.kicad_pcb    # layout da PCB
├── 🖼️ Zat_TitleBlock.kicad_wks          # moldura ZAT ELECTRONIC
├── 🎨 assets/                           # banner, divisor, rodapé e logo NextPCB
├── 🧊 packages3D/                       # modelos 3D dos renders
│   └── (modelos STEP do Pico, Pico H/W/2 e da barra 1×40 90°)
├── 📦 production/                       # Gerber + furação
├── 🖼️ imagem_1.png · imagem_2.png · imagem_3.png   # renders 3D
├── LEIA-ME_REVISAO_R02.md            # notas da revisão
├── LEIA-ME_REVISAO_R03.md            # notas da revisão
├── 📜 LICENSE                           # CERN-OHL-S-2.0
└── 📄 README.md
```

> [!NOTE]
> O projeto usa as bibliotecas padrão do KiCad e as bibliotecas globais **ZAT** (símbolos e footprints `ZAT_*`, incluindo `ZAT_Logo`), mantidas fora deste repositório. Notas de revisão: [`LEIA-ME_REVISAO_R02.md`](LEIA-ME_REVISAO_R02.md), [`LEIA-ME_REVISAO_R03.md`](LEIA-ME_REVISAO_R03.md).

---

## 📅 Histórico

| Data | Revisão | O que mudou |
|:-:|:-:|:--|
| 13/11/2026 | R02 | Qualidade e didática: cantos arredondados, grupos de pinos e GND em caixa na frente, tabela de funções no verso, função de cada pino no esquemático — ver `LEIA-ME_REVISAO_R02.md` |
| 13/11/2026 | R03 | Verso refeito com tabelas de traços (letra 1,0 mm), tabela de alimentação/controle, quadro de atenção 3,3 V e net class POWER por padrão de nome — ver `LEIA-ME_REVISAO_R03.md` |
| 05/12/2026 | R03 · Edição NextPCB | 🤝 **Edição ZAT ELECTRONIC × NextPCB**: logo oficial da NextPCB (Completo 32,2 × 6 mm) na serigrafia, novos renders e pacote Gerber em `production/` |
| 07/12/2026 | R03 · Edição NextPCB | 📝 Novo README com a parceria e a série Protoboard 90° |

### 🗓️ Linha do tempo da parceria

| Data | Marco |
|:-:|:--|
| 03/12/2026 | 🤝 Proposta da NextPCB e parceria aceita pela ZAT ELECTRONIC |
| 05/12/2026 | 🖨️ Logo oficial da NextPCB aplicado na serigrafia das 3 placas da série |
| 07/12/2026 | 🐙 READMEs da série renovados no GitHub |
| 🔜 | 🏭 Fabricação dos protótipos na NextPCB |
| 🔜 | 💼 Posts no LinkedIn: projeto → placas nuas → montadas → em uso |

---

## 🌎 English

<details open>
<summary><b>🇺🇸 Project summary for the international community</b></summary>

<br/>

**RASPBERRY PI PICO PROTOBOARD 90°** is an adapter that stands the **Raspberry Pi Pico (RP2040)** upright on the breadboard. Two 1×20 female headers hold the Pico and all 40 pins are routed to a single 1×40 right-angle header on the board edge, so the dev board takes **only one row of breadboard holes** and the rest of the breadboard stays free for your circuit.

> 💡 *Adapters that stand the ESP32, ESP32-S3 or Raspberry Pi Pico upright on the breadboard: one row of holes, the whole breadboard free for your circuit, and the full GPIO map printed on the back as a bench reference card.*

- 🧱 2-layer FR-4, 1.6 mm · 106.68 × 46.26 mm · **100% THT** · **no vias**
- 🗺️ Pin names on the front silkscreen and a **GPIO function map on the back**
- 🧲 Removable dev board · pin *n* of the header = pin *n* of the board
- 🛠️ Designed in **KiCad 10** · Gerber and drill files ready in [`production/`](production/)

🤝 This **co-branded edition** is made **in partnership with [NextPCB](https://www.nextpcb.com/)**: the NextPCB logo is on the silkscreen of the three Protoboard 90° boards and the prototypes are manufactured by NextPCB. The whole journey, from KiCad to bare boards, assembly and use on the breadboard, will be shared on LinkedIn, GitHub, Instagram and YouTube. **Thank you, NextPCB, for supporting open hardware and the Brazilian maker community!** 🇧🇷🤝🇨🇳

📜 Licensed under **CERN-OHL-S-2.0** · Source location: <https://github.com/zatelectronic/PICO_RP2040_PROTOBOARD_90>

</details>

---

## 📜 Licença

<div align="center">

[![CERN-OHL-S-2.0](https://img.shields.io/badge/CERN%20OHL-S%20v2-0033A0?style=for-the-badge)](LICENSE)

</div>

Copyright © 2026 **Kenneth Pereira Aguiar (Kenneth Zat) · ZAT ELECTRONIC**

Este projeto é **hardware aberto** sob a **CERN Open Hardware Licence Version 2 — Strongly Reciprocal** (`CERN-OHL-S-2.0`). O texto completo está em [`LICENSE`](LICENSE).

| ✅ Você pode | 📌 Desde que |
|:--|:--|
| 🔍 Estudar, copiar e modificar o projeto | Mantenha os avisos de autoria e de licença |
| 🏭 Fabricar e vender as placas | Indique onde está o código-fonte do projeto |
| 🔁 Distribuir versões modificadas | Publique as fontes modificadas sob a mesma licença |

> [!NOTE]
> 📍 **Source Location** (localização das fontes): <https://github.com/zatelectronic/PICO_RP2040_PROTOBOARD_90>
>
> Distribuído **sem garantia** de qualquer tipo, inclusive de comercialização ou adequação a um propósito específico. Leia as seções 6 a 8 da licença.

`SPDX-License-Identifier: CERN-OHL-S-2.0`

---

## 💡 Sobre o autor

<div align="center">

**Kenneth Zat** · Engenheiro Eletrônico · Fundador da **ZAT ELECTRONIC**

*"Não basta projetar o hardware, é preciso dar vida à placa."* ⚡

[![Site](https://img.shields.io/badge/%F0%9F%8C%90%20Site-zatelectronic.github.io-black?style=for-the-badge)](https://zatelectronic.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kennethzat-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kennethzat)
[![YouTube](https://img.shields.io/badge/YouTube-@kennethzat-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@kennethzat)
[![Instagram](https://img.shields.io/badge/Instagram-@ZATELECTRONIC-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/zatelectronic)
[![GitHub](https://img.shields.io/badge/GitHub-zatelectronic-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zatelectronic)
[![E-mail](https://img.shields.io/badge/%E2%9C%89%EF%B8%8F%20E--mail-contato@zatelectronic.com.br-blue?style=for-the-badge)](mailto:contato@zatelectronic.com.br)

**Em parceria com [NextPCB](https://www.nextpcb.com/)** 🤝 · ⭐ **Gostou? Deixe uma estrela no repositório!** ⭐

</div>

<img src="assets/rodape.svg" width="100%" alt="ZAT ELECTRONIC × NextPCB · Made in Brazil"/>

<div align="center"><sub>📜 CERN-OHL-S-2.0 · © 2026 Kenneth Zat · ZAT ELECTRONIC</sub></div>
