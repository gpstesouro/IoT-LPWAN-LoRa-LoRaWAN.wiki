![Figura_2_0](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_0.jpg)

Figura_2_0 (ATENÇÃO) Página em construção

***
# 2. CONCEITOS BÁSICOS

>“O **bom marinheiro** é aquele que sabe tocar o barco, não importa o jeito do mar. Não tenta domesticar o oceano, mas a si mesmo.”

**Este capítulo trata sobre os conceitos teóricos básicos para compreensão dos parâmetros de configuração que efetivam as transmissões das mensagens via rádio frequência ou transceptor**. Vamos iniciar pelo alicerce da nossa estrutura: a **camada LoRa física (LoRa physical layer)**.

![Figura_2_1](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_1.jpg)

Figura_2_1 (adaptada) Estrutura de camadas de protocolos

LoRa™ é uma sigla derivada da abreviatura de _**Lo**ng **Ra**nge_ (longo alcance) e trata-se de uma tecnologia proprietária da empresa Semtech™ que se utiliza de uma variante da técnica de modulação do sinal de rádio denominada Espalhamento Espectral por _Chirp_ (_Chirp Spread Spectrum_, CSS). Esta técnica **se processa na camada física (PHY)**, o sinal a ser transmitido ["modula por deriva-arrasto"](https://www.youtube.com/watch?v=nfH6tO0VnJc), fazendo o _drift_ de uma portadora de frequência variável (_chirp-up_ ou _chirp-down_) ao longo do tempo, cujo valor de frequência percorre o intervalo da largura de banda definida. As frequências da portadora LoRa situam-se na faixa sub-GHz não licenciada ISM (_Industrial, Scientific and Medical_); no entanto, nosso foco será no intervalo de **915-928 MHz**.

![Figura_2_2](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_2.jpg) 

Figura_2_2 (adaptada) Frequência da portadora e Largura de Banda [(Fonte)](https://youtu.be/Ysso5M7b-fE)

Fica frio (❄️), mas o assunto Espalhamento Espectral por Chirp (CSS) é o mais intricado da modulação RF LoRa. A modulação CSS (também denominada [Chirp Modulation Spread Spectrum, CMSS](https://www.amazon.com/Chirp-Spread-Spectrum-Modulation-Technique/dp/3838304020)), graças ao "jogo" que faz com Fator de Espalhamento (SF), Largura de Banda (BW) e [Taxa de Correção de Erro (CR) combinada com _whitening_ e _interleaving_];  **opera o "milagre" de recuperar o sinal**, mesmo há alguns decibéis abaixo do nível de ruído, garantindo propriedades como: robustez contra interferências e bom comportamento do sinal diante de fenômenos físicos como o multipercurso e efeito _doppler_. É claro, isto tem um preço, supostamente, "alarga-se" a largura de banda que seria necessária para realizar a mesma transmissão de informação, característica a qual vou apelidar de: "_narrowband no mucho_". Curiosidade: CHIRP significa Compressed High Intensity Radar Pulse, sendo técnica inicialmente utilizada para fins militares. Uma melhor compreensão do assunto requer fundamentos como [FHSS](https://www.youtube.com/watch?v=CkhA7s5GIGc), [**DSSS**](https://www.youtube.com/watch?v=-1mxYWvfVWQ) e [_decoding_](https://revspace.nl/DecodingLora); mas sugiro concluir a leitura do capítulo antes de navegar pelos links. 

Segura a "onda LoRa" marinheiro!

![Figura_2_3](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_3.jpg) 

Figura_2_3 Sinal Espectral - LoRa [(Fonte)](https://static1.squarespace.com/static/54cecce7e4b054df1848b5f9/t/57489e6e07eaa0105215dc6c/1464376943218/Reversing-Lora-Knight.pdf) [(Complemento)](http://leobodnar.com/balloons/files/LoRa/LoRa-2.gif)

A **camada de enlace é a ponte entre a camada de rede e a camada física**, sendo encarregada de montar os envelopes de dados chamados de frames ou quadros. Cabe a camada de enlace, comumente, prover os seguintes serviços: (i) protocolo de controle de acesso ao meio que determina regras de transmissão e recepção dos frames; (ii) enquadramento de dados (formato do frame que será visto adiante); e (iii) detecção e correção de erros executado por hardware. O limiar da camada de enlace e rede que separa LoRa&LoRaWAN parece um tanto "nebuloso"; mas aos poucos vamos procurar defini-lo dentro da camada HAL (_Hardware Abstraction Layer_), representada na Figura_2_1. Desculpe-me, nesta altura do campeonato, USB e SPI dispensam apresentações.

Já LoRaWAN, é algo diferente apesar de complementar; define a arquitetura do sistema, a camada lógica de endereçamento (identificadores e chaves), o roteamento dos _payloads_ e o tratamento dos comandos MAC (_Media Access Control_), sendo assunto para o próximo capítulo. Aliás, este é o único parágrafo em que se faz referência ao LoRaWAN, tudo mais é sobre tecnologia LoRa pura (LoRa "raiz").

***
## 2.1. MODELOS DE TRANSCEPTORES LoRa
O avanço na quantidade de soluções IoT é inumerável, fazendo surgir uma grande diversidade de [produtos sensores e atuadores](https://iotopenlabs.io/home/catalogo-de-solucoes/) no mercado, alguns dos quais se utilizando de transceptores LoRa para prover a conectividade. No entanto, os fabricantes dos chips LoRa (componentes rádio) não são tantos, quase único (Semtech). Segue tabela com uma pequena amostra de possíveis plataformas para desenvolvimento de protótipos. Às vezes é melhor ficar quieto, mas fruto de uma rápida leitura dos _Datasheets_ dos componentes HopeRF, suscitou-me estranheza tamanha similaridade com os da Semtech. Pura coincidência! A China vem se mostrando voraz na área de IoT e conectividade.

Transceptor (Componentes)|Módulos Simples (interface SPI ou USB)|Módulos Modem (UART - comandos AT)|Plataforma de Desenvolvimento
---|---|---|---
**Semtech**: SX1272/73 ou [SX1276/77/78/79](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE)|inAir9B (ModtroniX)|[Módulo-LoRaWAN](https://www.radioenge.com.br/solucoes/iot/17-modulo-lorawan.html) (Radioenge)|[*Dragino](http://wiki.dragino.com/index.php?title=Lora_Shield) [*Esp32-LoRa-V2 (Heltec)](https://heltec.org/project/wifi-lora-32/) [*Wise-DS1510](https://www.advantech.com.br/products/todatasheet/8301523b-b190-43bc-9545-f51b5c7ceb43?utm_source=corpsite)
Semtech: ...|+++|[ATSAMR34/35*](http://ww1.microchip.com/downloads/en/DeviceDoc/SAMR34-R35-Low-Power-LoRa-Sub-GHz-SiP-Data-Sheet-DS70005356B.pdf) (Microchip)|+++
Semtech: ...|+++|[RN2903](http://ww1.microchip.com/downloads/en/DeviceDoc/RN2903-LoRa-Technology-Transceiver-Module-Data-Sheet-DS50002390H.pdf) / [RN2483](http://ww1.microchip.com/downloads/en/devicedoc/50002346c.pdf) (Microchip)|[*DM14139](https://www.microchip.com/developmenttools/ProductDetails/DM164139) [*DM40001808B](https://ww1.microchip.com/downloads/en/DeviceDoc/LoRa%20Mote%20Users%20Guide.pdf)
HopeRF: [RF63](https://www.hoperf.com/ic/rf_transceiver/RF63W.html) / [RF69](https://www.hoperf.com/ic/rf_transceiver/RF69W.html)|[RFM95/96/97/98W](https://cdn.sparkfun.com/assets/learn_tutorials/8/0/4/RFM95_96_97_98W.pdf)|+++|[*Feather 32u4 LoRa](https://www.adafruit.com/product/3078)

> 🏭 É bom ser eclético! Por isso, guarde este link na manga: [SiP iMCP HT32SX](https://tudosobreiot.com.br/agora-ficou-facil-chegou-a-conectividade-sigfox-plug-play/) (HT Micron).

### 2.1.1. Correlação de Pinagem

O transceptor e o microcontrolador precisam estar interligados, é claro! Usualmente, conforme tratado no item anterior, há duas possibilidades de módulos: (i) Módulos Simples (interface SPI ou USB); ou (ii) Módulos Modem (UART - comandos AT). 

Em nossos exemplos práticos, **vamos focar na interface SPI (Serial Peripheral Interface)**, utilizando duas soluções: (i) Arduino Uno com RFM95W; e (ii) ESP32-LoRa-V2 (Heltec).

SX1276/77/78/79|Arduino_Uno(*)+RFM95W|Heltec ESP32-LoRa(V2)
---|---|---
Vcc (3,3 V)|Vcc (5 V)(**)|3,3 V
GND|GND|GND
SPI_SCK|SCK (D13)|5
SPI_MISO|MISO (D12)|19
SPI_MOSI|MOSI (D11)|27
SPI_RST ou NRESET|D9 ou D0|14
NSS, SS ou CS|D10|18
DIO0 (IRQ)|D2 ou D4|26
DIO1 (Modo LoRa)|-|35
DIO2 (Modo FSK)|-|34
DIO5 (Clk Out)|-|-

(\*) Nesta etapa o Arduino Uno atenderá bem as nossas necessidades, mas atente quanto a limitação de memória para carregar bibliotecas mais elaboradas e exigentes; (\**) atente quanto a tensão, possivelmente, faça-se necessário um conversor de tensão.

Estas informações de pinagem serão lançadas como parâmetros no _sketch_ (código) do Arduino IDE, conforme exemplificado no extrato a seguir para o Heltec ESP32-LoRa, usando a biblioteca LoRa `<LoRa.h>` (recordando, por enquanto "LoRa pura"). Maiores esclarecimentos sobre programas e bibliotecas constam na parte prática do capítulo, este código é apenas um "aperitivo".
```
//include libraries
#include <SPI.h>
#include <LoRa.h> 
...
 // Iniciar a comunicação SPI (Opcional)
 SPI.begin(LORA_SCK_PIN, LORA_MISO_PIN, LORA_MOSI_PIN, LORA_SS_PIN); //(5, 19, 27); caso Heltec ESP32-LoRa
 // Setar os pinos LoRa
 LoRa.setPins(LORA_SS_PIN, LORA_RST_PIN, LORA_DI00_PIN); //(18, 14, 26); caso Heltec ESP32-LoRa
 ...
```

***
## 2.2. PARÂMETROS DE CONFIGURAÇÃO

É importante reforçar que **ao lidarmos com LoRa estamos operando equipamentos de rádio frequência ou transceptores, isto implica que transmissor e receptor, obrigatoriamente, estejam na mesma sintonia**; ou seja, os parâmetros de configuração devem ser, devidamente, combinados para o estabelecimento da comunicação. É justo sobre estes **ajustes de configuração dos parâmetros principais** (há muitos outros) que trataremos nos próximos subtópicos.

Como vamos destrinchar os parâmetros de configuração de um transceptor (_transceiver_), a fonte de informação mais fidedigna é o [SX1276/77/78/79 _Datasheet_](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE) do modem. Iremos nos deter no modelo SX1276, mais usual nos produtos desenvolvidos no Brasil.

Modelos de Modens (*)|Range Freq. (**)(MHz)|Spreading Factor, SF|Bandwidth, BW (kHz)|Taxa de TX (***)(kbps)|Sensibilidade (dBm)
:---:|:---:|:---:|:---:|:---:|:---:
**SX1276**|**137-1020**|**6-12**|**7,8-500**|**0,018-37,5**|**-111 a -148**
SX1277|137-1020|6-9|7,8-500|0,11-37,5|-111 a -139
SX1278|137-525|6-12|7,8-500|0,018-37,5|-111 a -148
SX1279|137-960|6-12|7,8-500|0,018-37,5|-111 a -148

(\*) Estes modens são capazes de operar nas modulações: **LoRa**, OOK, FSK, GFSK, MSK e GMSK; (\**) justo pelo extenso range do componente {_LF: [Band3(137-175) e Band2(410-525)} e {_HF: [Band1(862-1020)]} atente quanto ao casamento de impedância da antena e regulamentações locais de uso do espectro de frequência; e (\***) a Taxa de Transmissão (Effective Bitrate) depende do _spreading factor_ (SF), da _bandwidth_ (BW) e da _code rate_ (CR), que veremos mais adiante (2.2.14).

🤲 **TAREFA DE PESQUISA:** acesse o link do [_Datasheet_](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE), percorra até página 90 e observe na Tabela 41 (Resumo dos Registradores) as seguintes linhas de endereço (Address): 0x01, 0x06, 0x07, 0x08, 0x09, 0x19, 0x1A, 0x1B, 0x1D, 0x1E, 0x20, 0x21, 0x33 e 0x39, 0x3B. 🤲 

Estes registradores, que armazenam os parâmetros de configuração, determinam a "sintonia" entre o transmissor (Tx) e o  receptor (Rx) em conexão ponto-a-ponto, _half-duplex_, sendo exatamente o conteúdo abordado a seguir.

***
### 2.2.1. Modulação (0x01 - RegOpMode)
Os componentes SX127* podem operar tanto na modulação FSK/OOK quanto em LoRA [Bit 7]. Portanto, **tanto o transmissor quanto receptor, impositivamente, tem que ser setados na mesma modulação para que se comuniquem.** Apenas a título de informação, é interesse também observar os modos de operação do transceptor [bit 2-0], cuja configuração é ajustada pelo algoritmo/biblioteca de operação, conforme o estado momentâneo do rádio.

![Figura_2_4](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_4.jpg) 

Figura_2_4 Registrador de Modulação

***
### 2.2.2 Frequência da portadora [(0x06)(0x07)(0x08) - RegFrfMsb/Mid/Lsb]
Neste subtópico realizaremos operações matemáticas. Na prática se insere a frequência da portadora como parâmetro de uma rotina que se encarrega deste processamento; mas façamos as contas, pelo menos uma vez, para fazer jus à "prova dos nove".

```
🤲  Registrador (0x06, 0x07 e 0x08) => valor em hexa 0x'6c8000' => transformado em decimal 7.110.656
2^19 => 524.288
Na fórmula: (32.000.000 x 7.110.656)/524.288
Frequência: 434.000.000 Hz ✔️
-------------------------------------
Cálculo inverso para Freq: 915,2 MHz
Reg = (915.200.000 x 2^19)/32.000.000
Reg =  14.994.636,8 (não faça aproximação) => transformado em hexa 0x'e4cccc' ✔️
```
![Figura_2_5](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_5.jpg) 

Figura_2_5 Registradores da Frequência

**Sim, já tá ligado, transmissor (Tx) e receptor (Rx) tem que estar na mesma frequência.**

***

### 2.2.3. Potência de transmissão (0x09 - RegPaConfig)
O descasamento deste parâmetro entre Tx e Rx não é um impeditivo ao estabelecimento de uma efetiva transmissão; no entanto, anomalias de unilateralidade quando se afastam os dispositivos pode ser - pode ser - por conta do ajuste da potência de transmissão de um deles. Trata-se de um parâmetro a ser observado e ajustado, conforme a necessidade, já que implica a variação do consumo de energia. RFO (até +14 dBm) significa saída de RF e _PA_BOOST_ (até +20 dBm) é saída de RF amplificada. Caso precise bulir nisto, pesquise mais e saiba bem o que está fazendo! 

![Figura_2_6](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_6.jpg) 

Figura_2_6 Registrador de Potência

***
### 2.2.4. Relação Sinal-Ruído (_Signal-to-Noise Ratio_, SNR) (0x19 - PacketSnr)
Trata-se de uma parâmetro apenas de leitura (_read_) que fornece a relação sinal-ruido (SNR) do último pacote recebido. A SNR indica a situação do sinal recebido com relação ao patamar do nível de ruído, podendo ser positivo (SNR > 0, acima do nível de ruído) ou negativo (SNR < 0, abaixo do nível de ruído). Este **valor varia de +10 dB (sinal limpo) a -20 dB (sinal degradado)**, a depender do SF adotado na transmissão. 

**_Rx Sensitivity (dBm) = -174 + 10log(BW) + SNR Limit (dB) + Noise Figure (dB)_**

**_Link Budget (dBm) = Tx Power(dBm) - Rx Sensitivity (dBm)_**

![Figura_2_7](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_7.jpg) 

Figura_2_7 Análise de SNR e RSSI [(Fonte)](https://www.youtube.com/watch?v=RpTw1fGhI68)

***
### 2.2.5. Indicador de Intensidade do Sinal Recebido (_Received Signal Strength Indication_, RSSI) [(0x1A - PacketRssi) (0x1B - Rssi)]

São também parâmetros apenas de leitura que fornecem o RSSI do último pacote recebido e do valor corrente. 

O RSSI refere-se a potência do sinal recebido em miliwatts e é medido em dBm. Este valor pode ser interpretado como o quão límpido um receptor pode "ouvir" um sinal emitido.  A medida RSSI (dBm) é um valor negativo e quanto mais próximo de zero, mais forte o sinal. Este **valor varia de -30 dBm (forte) a -120 dBm (sinal fraco)**. 

![Figura_2_8](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_8.jpg) 

Figura_2_8 Registradores SNR e RSSI 

***
### 2.2.6. Largura de Banda (_Bandwitch_, BW) (0x1D - RegModemConfig1)[7-4] 
- 7,8 kHz - ... -  500 kHz
- An increase in signal bandwidth permits the use of a higher effective data rate, thus reducing transmission time at the expense of reduced sensitivity improvement. There are of course regulatory constraints in most countries on the
permissible occupied bandwidth. Contrary to the FSK modem which is described in terms of the single sideband
bandwidth, the LoRa® modem bandwidth refers to the double sideband bandwidth (or total channel bandwidth). 
- In the lower band (169 MHz), the 250 kHz and 500 kHz bandwidths are not supported.

![Figura_2_9](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_9.jpg) 

Figura_2_9 Registrador BW, CR e _Header_ 

***
### 2.2.7. Taxa de Correção de Erro (_Error Correction Rate_, CR) (0x1D - RegModemConfig1)[3-1]
A Taxa de Correção de Erro (_Error Correction Rate_, CR) é uma técnica de redundância FEC (_Forward Error Correction_) para realizar a recuperação da mensagem, corrigindo os erros (desde que num patamar razoável) provenientes de canais de comunicações ruidosos ou não confiáveis. 

![Figura_2_10](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_10.jpg) 

Figura_2_10 _Coding Rate_ (CR) [(Fonte)](https://youtu.be/1zwCYYx1i2I) 

O valor de CR varia de 1 (0b001) a 4 (0b100) e influência na proporção da mensagem que consiste em efetiva informação e a parcela (_overhead_) que será empregada para corrigir os eventuais erros na recepção.

***
### 2.2.8. Cabeçalho - Explícito ou Implícito (_Bandwitch_, BW) (0x1D - RegModemConfig1)[0] 

(🚧) 

***
### 2.2.9. Fator de Espalhamento (_Spreading Factor_, SF) (0x1E - RegModemConfig2)[7-4]
O SF pode ser ajustável de 7 a 12 (SF=6, trata-se de exceção que requer configurações especiais) e define o número de bits (fatia da mensagem) que será codificado em cada símbolo (SF) que comporta (2^SF) chips (não confundir com _chirp_, mencionado anteriormente). A Figura_2_11 apresenta um diagrama para SF=7, o que significa que cada chips representa um valor no intervalo de 0 a 127, em razão de 2^7 = 128 _chips_.

![Figura_2_11](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_11.jpg) 

Figura_2_11 Símbolo, SF e _Chips_ [(Fonte)](https://www.youtube.com/watch?v=0FCrN-u-Vpw)

Agora a "cobra vai fumar" e fará sentido a citação jocosa "_narrowband no mucho_" lá de cima, lembra? Observe na Figura_2_12, a mesma largura de banda (eixo vertical) enquanto o fator de espalhamento (SF7, SF8, SF9, ...), representado no eixo horizontal, se alastra (consome) cada vez mais tempo. Num comparativo dentre transmissões SF7 e SF8, o tempo de duração entre os chips sucessivos, respectivamente contendo 7 e 8 bits por símbolo, passa a ser dobrado, o que reduz a taxa de transmissão, praticamente, pela metade. Assim sendo, o tempo de transmissão (_Timer on Air_, ToA) é mais alongado; no entanto, é graças a este artifício de transmitir em menor cadência, somado a correção de erros que veremos adiante, que se tem a capacidade de captar sinais débeis (SNR negativo) e, portanto, incrementar a sensibilidade e o alcance por parte dos receptores LoRa.

![Figura_2_12](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_12.jpg) 

Figura_2_12 Fator de Espalhamento vs intervalo de duração de cada Símbolo [(Fonte)](https://www.youtube.com/watch?v=r84GMLeiqg8)

Por último, mas de suma importância, **Tx e Rx precisam ter combinado o mesmo SF**. Outro característica da modulação LoRa é a ortogonalidade entre diferentes fatores espectrais (SF); em razão disso, múltiplos quadros podem ser transmitidos simultaneamente no mesmo canal, contanto que utilizem diferentes SF.

***
### 2.2.10. Verificação Cíclica de Redundância (_Cyclic Redundancy Check_, CRC) (0x1E - RegModemConfig2)[2] 

![Figura_2_13](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_13.jpg) 

Figura_2_13 Registrador SF, TxContinuousMode e CRC 

***
### 2.2.11. Comprimento do Preâmbulo (_Preamble Length_) [(0x20)(0x21) - RegPreambleMsb/Lsb]


![Figura_2_14](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_14.jpg) 

Figura_2_14 Registradores do Preâmbulo 

***
### 2.2.12. Palavra de Sincronismo (_Sync Word_)  (0x39 - RegSyncWord) 

Faz as vezes de ID da rede, de modo que apenas as mensagens dos dispositivos configurados com a mesma “palavra de sincronização” (identificador da rede) sejam consideradas. Esta informação é inserida no preâmbulo.

![Figura_2_15](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_15.jpg) 

Figura_2_15 Registrador da Palavra de Sincronismo 

***
### 2.2.13. Inversão IQ (_Invert IQ_) (0x33 - RegInvertIQ)[6:RX] [0:TX] (0x3B - RegInvertIQ2)

Tô levando um tempo para entender isto aqui! Em construção: 🚧 

![Figura_2_16](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_16.jpg) 

Figura_2_16 Registrador Inversor-IQ

***
🤲  **TAREFA DE ANÁLISE:** a Figura_2_17 apresenta um relatório, tal qual o que será expedido no exercício prático 2.4.1. Faça uma análise dos valores contidos nos registradores desta amostragem. 🤲 

![Figura_2_17](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_17.jpg) 

Figura_2_17 _Print Screen_ dos Registradores

***
### 2.2.14. IMPORTANTE SÍNTESE: com uma fórmula e uma tabela 

Há três parâmetros fundamentais que terão influência sobre a Taxa de Transmissão (Effective Bitrate - Rb) em bps: (i) _spreading factor_ (SF) [7...12]; (ii) da _bandwidth_ (BW) em Hz [125.000, 250.000 e 500.000];  e (iii) da _code rate_ (CR) [1...4]. Pois então, esta influência é mensurada pela seguinte equação:

Fórmula:
__Rb = (SF*(4/(4+CR))*BW) / 2^SF__


A tabela a seguir, produzida em parte pela fórmula acima, mostra a relação entre cenários com diferentes largura de banda, SF e CR. Observa-se que quanto maior o SF, menor a taxa de transmissão e maior o tempo no ar, o que implica em um maior consumo de energia. Por outro lado, quanto maior SF, melhor é a sensibilidade do receptor. Um aumento na banda, proporciona um aumento na taxa implicando em um menor consumo e uma pequena perda da sensibilidade.

BW(kHz)|CR|SF|Time-on-Air(ms)|Sensibilidade(dBm)|Rb(bps)|Energia(mJ)|Energia(MJ/Byte)
:---:|:---:|:---:|---:|:---:|---:|---:|:---:
125|1|7|41,22|-123|5.468,75|15,46|0,50
``|**1**|10|247,81|-132|976,56|92,93|2,46
``|1|12|991,23|-137|292,97|371,71|9,81
``|4|7|53,50|-123|3.417,97|20,06|0,52
``|**4**|10|296,96|-132|610,35|111,36|2,46
125|4|12|1.187,84|-137|**183,11**|445,44|10,51
250|1|7|20,61|-12|10.937,50|7,73|0,25
``|**1**|10|123,90|-129|1.953,13|46,46|1,23
``|1|12|495,62|-134|585,94|185,86|4,91
``|4|7|26,75|-120|6.835,94|10,03|0,26
``|**4**|10|148,48|-129|1.220,70|55,68|1,23
250|4|12|593,92|-134|366,21|222,72|5,26
500|1|7|10,30|-117|**21.875,00**|3,86|0,13
``|**1**|10|61,95|-126|3.906,25|23,23|0,61
``|1|12|247,81|-131|1.171,88|92,93|2,45
``|4|7|13,38|-117|13.671,80|5,02|0,13
``|**4**|10|72,24|-126|2.441,41|27,84|0,61
500|4|12|96,96|-131|732,42|111,36|2,63

Fonte: [Uso da tecnologia LoRaWAN para monitoramento de dados ambientais](https://wiki.sj.ifsc.edu.br/images/7/77/TCC290_Thiago_Werner.pdf), TCC de Thiago Werner. 


***
## 2.3. FORMATO DO FRAME (quadro LoRaWAN)

Até então, estamos falando estritamente de camada física, tratando: (i) frequência de utilização, (ii) correlação de pinagem entre uC e rádio, e (iii) parâmetros de configuração e modulação do transceptor; (iv) neste tópico, finalizamos com o frame ou quadro LoRaWAN, que apresenta a constituição dos blocos de informações da camada física. 

![Figura_2_18](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_18.jpg) 

Figura_2_18 Formatação da mensagem - LoRa

* Pág. 29 do Datasheet.
* The payload of each transmission can range from 2–255 octets, and the data rate can reach up to 50 Kbps when channel aggregation is employed. The
modulation technique is a proprietary technology from Semtech.

A estrutura do pacote na camada física inclui um preâmbulo, um cabeçalho opcional e a carga útil de dados. O preâmbulo é usado para sincronizar o receptor com o transmissor e pode ter um comprimento de 10 a 65.536 símbolos no total. A parte fixa do preâmbulo consiste em quatro símbolos, e o resto é programável com um comprimento mínimo de seis símbolos e um comprimento máximo de 65.532 [Reg]. O preâmbulo começa com uma sequência de símbolos upchirp constantes que são programáveis ​​e ajudam a detectar o início do quadro. A parte programável é seguida por dois símbolos chirp que codificam a palavra de sincronização que é usada para a sincronização de quadros. Normalmente, os dois chirps irão modular valores opostos, por exemplo, (x) e (N- x). Quando o receptor detecta três chirps consecutivos, com o primeiro não modulado (upchirp), o segundo modulado com o primeiro valor (x) e o terceiro modulado com o valor oposto (N- x), um novo quadro é detectado. A palavra de sincronização também pode ser usada para distinguir entre dispositivos de redes diferentes usando valores diferentes para cada rede. A seguir, o preâmbulo termina com dois símbolos downchirp que são usados ​​para sincronização de frequência. Após os dois últimos símbolos, um tempo de 0,25 símbolo representa um tempo de silêncio usado para permitir que o receptor alinhe o tempo. Observe que o transmissor e o receptor devem conhecer o SF com antecedência para detectar o preâmbulo, pois o tamanho do preâmbulo é dimensionado com o SF e, portanto, não há um preâmbulo único para todos os SFs.

Opcionalmente, o preâmbulo é seguido por um cabeçalho físico. Nesse caso, o cabeçalho contém o comprimento da carga útil em bytes, a taxa de código FEC da carga útil e o CRC do cabeçalho. O cabeçalho é sempre protegido com FEC com a maior taxa de código de 4/8. Se esses três parâmetros forem conhecidos com antecedência, o cabeçalho pode ser removido completamente. Isso diminui o tempo no ar do pacote. Neste caso, o mecanismo de cabeçalho implícito é aplicado, onde os parâmetros do cabeçalho são fixados de antemão em ambas as extremidades: receptor e transmissor. A carga útil contém pacotes de controle de camada LoRaWAN MAC (assunto para o próximo capítulo) ou pacotes de dados. Opcionalmente, a carga útil pode ser seguida por um CRC de carga útil. A estrutura do frame é mostrada na figura a seguir.

Estamos entrando em terreno de areia movediça porém, caso queira se afundar até o pescoço para entender sincronização de frequência e tempo no receptor constante no **preâmbulo de cada pacote**, esse [artigo](https://hal-cea.archives-ouvertes.fr/cea-02280910/document) pode ajudar. Leve junto um escafandro, só não vale dizer que eu não avisei (🤦‍♂️).


Antes da prática, vamos somente triscar no limiar entre a camada física e a camada de enlace, realizando por meio da figura abaixo um complemento a Figura_2_18, que representa uma prévia do próximo capítulo.

![Figura_2_18a](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_18a.jpg) 

Figura_2_18a Fonte: Livro "Practical IoT Hacking - The Definitive Guide to Attacking the Internet of Things", de Fotios Chantzis, Ioannis Stais, Paulino Calderon, Evangelos Deirmentzoglou, Beau Woods (Pág. 323).

***
## 2.4. PRÁTICAS 🤲 🤲 🤲 🤲 

Agora que já dispomos de conhecimentos sobre os tipos de modens, pinagem e os parâmetros de configuração principais dos transceptores, podemos explorar com propriedade as funções das bibliotecas disponíveis para "LoRa pura", ponto-a-ponto (_Peer-to-Peer_, P2P) ou conexão pontual. 

Primeiro, façamos uma listagem de algumas das bibliotecas disponíveis.
Biblioteca|Versão|Autor|Observação
---|---|---|---
[LoRa](https://github.com/sandeepmistry/arduino-LoRa)|0.7.2|Sandeep Mistry|Ok (somente LoRa e bem funcional)
[Heltec ESP32 Dev-Boards](https://github.com/HelTecAutomation/Heltec_ESP32)|1.1.0|Heltec Automation|Ok (LoRa e demais recursos ESP32)
LoRaNow|1.0.5|Luiz Henrique Cassettari|Não testado (🚧)
LoRaLayer2|1.0.1|Grant Gallo|Não testado (envolve Mesh) (🚧)
RadioHead|xxx|Mike McCauley|[Não consta no repositório oficial](https://www.airspayce.com/mikem/arduino/RadioHead/) (🚧) 

Nos exemplos serão utilizadas as bibliotecas: (i) [LoRa](https://github.com/sandeepmistry/arduino-LoRa); e (ii) [Heltec ESP32 Dev-Boards](https://github.com/HelTecAutomation/Heltec_ESP32). É esperado como pré-requisito ter alguma familiaridade com a plataforma Arduino IDE, apesar de iniciarmos com o básico. Uma lista completa das bibliotecas pode ser obtida neste [link](https://www.arduino.cc/search?tab=reference&q=lora) da IDE Arduino.

*** 
### 2.4.0. GetChipID do ESP32 _Series_
Este exercício é o "marco zero" (.0), caso esteja utilizando um ESP32 Series. Fazendo uma analogia, iremos obter o número da "placa do auto" (Chip ID ou MAC address - 6 bytes) e o número do "chassi" (_license_) do dispositivo (ESP32-LoRa). Há bibliotecas que exigem este requinte de informação para identificar o dispositivo (end-device) e habilitar a execução da _sketch_.
- [ ] instalar o software Arduino IDE, [se ainda não o fez](https://blogmasterwalkershop.com.br/arduino/arduino-instalacao-e-configuracao-no-windows/);
- [ ] ajustar o Arduino IDE para lidar com ESP32, [se ainda não o fez](https://www.fernandok.com/2019/03/instalacao-do-esp32-lora-na-arduino-ide.html);
- [ ] abrir Arquivo e carregar a _sketch_ exemplos:  `ESP32` => `ChipID` => `GetChipID` para obter o ID no console (monitor serial);
- [ ] de posse do ID, acessar o [link](https://resource.heltec.cn/search/) para consultar a _license_; e
- [ ] guarde estas informações (ID e _license_) num cantinho reservado.
> Nunca se sabe, se precisar fazer um caminho diferente, dê uma olhada neste [link](https://randomnerdtutorials.com/get-change-esp32-esp8266-mac-address-arduino/).

***
### 2.4.1. Leitura do status dos registradores
No _software_ Arduino IDE, utilizando a biblioteca LoRa vamos rodar a _sketch_ exemplos: `LoRa` => `LoRaDumpRegisters`. Trata-se de um código simples mais bastante didático, uma vez que apresenta no monitor serial a configuração dos registradores do transceptor.

Após compilado e gravado o código: (i) abra a janela do monitor serial; (ii) ajuste o _data rate_ para 9600 bps; e (iii) de um _reset_ (acione o botão RST) no microcontrolador ESP32-LoRa. Analise o resultado!
```
/*
  LoRa register dump  <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<ESP32-LoRa-V2<<<<

  This examples shows how to inspect and output the LoRa radio's
  registers on the Serial interface
*/
#include <SPI.h>              // include libraries
#include <LoRa.h>

void setup() {
  Serial.begin(9600);               // initialize serial
  while (!Serial);

  Serial.println("LoRa Dump Registers");

  // override the default CS, reset, and IRQ pins (optional)
  // LoRa.setPins(18, 14, 26); // set CS, reset, IRQ pin <<<<<<<<<<<<<<<<<<ALTERADO<<<<

  if (!LoRa.begin(915.2E6)) {         // initialize ratio at 915 MHz <<<<<<ALTERADO<<<<
    Serial.println("LoRa init failed. Check your connections.");
    while (true);                   // if failed, do nothing
  }

  LoRa.dumpRegisters(Serial);
}


void loop() {
}
```

***
### 2.4.2. Realizar a troca de mensagens ponto-a-ponto
**É importante:** explore os exemplos e entenda a funcionalidade das APIs da [biblioteca LoRa](https://github.com/sandeepmistry/arduino-LoRa). Para a prática será necessário ter dois dispositivos: um como Transmissor (Tx) e outro na função de Receptor (Rx).
Exemplos |[APIs](https://github.com/sandeepmistry/arduino-LoRa/blob/master/API.md)
---|---
**[x] LoRaDumpRegisters**|**`LoRa.setPins()`; `LoRa.begin()`; `LoRa.dumpRegisters()`**
[ ] LoRaDuplex|`LoRa.setPins()`; `LoRa.begin()`; `LoRa.parsePacket()`; `LoRa.beginPacket()`; `LoRa.write()`; `LoRa.print()`; `LoRa.endPacket()`; `LoRa.read()`; `LoRa.available()`; `LoRa.packetRssi()`; `LoRa.packetSnr()`
[ ] LoRaDuplexCallback| `LoRa.setPins()`; `LoRa.begin()`; `LoRa.onReceive()`; LoRa.receive(); `LoRa.beginPacket()`; `LoRa.write()`; `LoRa.print()`; `LoRa.endPacket()`; `LoRa.read()`; `LoRa.available()`; `LoRa.packetRssi()`; `LoRa.packetSnr()`
**[x] LoRaReceiver**|**`LoRa.begin()`; `LoRa.parsePacket()`; `LoRa.available()`; `LoRa.read()`; `LoRa.packetRssi()`**
[ ] LoRaReceiverCallback|`LoRa.begin()`; `LoRa.onReceive()`; `LoRa.receive()`; `LoRa.read()`; `LoRa.packetRssi()`
**[x] LoRaSender**|**`LoRa.begin()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`**
[ ] LoRaSenderNonBlocking|`LoRa.begin()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`
[ ] LoRaSenderNonBlockingCallback|`LoRa.begin()`; `LoRa.onTxDone()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`
[ ] LoRaSetSpread|`LoRa.setPins()`; `LoRa.begin()`; `LoRa.setSpreadingFactor()`; `LoRa.parsePacket()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`; `LoRa.available()`; `LoRa.read()`; `LoRa.packetRssi()`; `LoRa.packetSnr()`
[ ] LoRaSetSyncWord|`LoRa.setPins()`; `LoRa.begin()`; `LoRa.setSyncWord()`; `LoRa.parsePacket()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`; `LoRa.available()`; `LoRa.read()`; `LoRa.packetRssi()`; `LoRa.packetSnr()`
[ ] LoRaSimpleGateway|`LoRa.setPins()`; `LoRa.begin()`; `LoRa.onReceive()`; `LoRa.onTxDone()`; `LoRa.disableInvertIQ()`; `LoRa.receive()`; `LoRa.idle()`; `LoRa.enableInvertIQ()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`; `LoRa.available()`; `LoRa.read()`
[ ] LoRaSimpleNode|`LoRa.setPins()`; `LoRa.begin()`; `LoRa.onReceive()`; `LoRa.onTxDone()`; `LoRa.enableInvertIQ()`; `LoRa.receive()`; `LoRa.idle()`; `LoRa.disableInvertIQ()`; `LoRa.beginPacket()`; `LoRa.print()`; `LoRa.endPacket()`; `LoRa.available()`; `LoRa.read()`

Cabe elucidar que esta biblioteca LoRa possibilita configurar os parâmetros do rádio diretamente, permitindo a comunicação com outros transceptores desde que  com os mesmos parâmetros. Os dados são difundidos em aberto e sem endereçamento (origem e destino). Nos exemplos, foi alterada a frequência central de 915 MHz para 915.2 MHz, com a finalidade de evitar que porção do sinal emitido [(_lower sideband_)](https://en.wikipedia.org/wiki/Sideband) viesse a triscar a **faixa proibida (907,5 - 915 MHz)**. Voltaremos a tratar de faixas de frequências no capítulo à frente. 

![Figura_2_19](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_19.jpg) 

Figura_2_19 Exemplos e APIs - Biblioteca LoRa

**IMPORTANTE:** procure rodar, compreender e explorar os demais exemplos da biblioteca LoRa de Sandeep Mistry. Não pule esta etapa, fuce um pouco procurando encontrar os parâmetros de configuração citados neste capítulo. 

***
### 2.4.3. Agora só para os **expert** ... (mas só LoRa)

Vamos começar a brincar como gente "quase grande". Agora já sabemos que simplesmente pegar uma _sketch_ `LoRaSender` de uma biblioteca (LoRa) e tentar receber com uma _sketch_ `OLED_LoRa_Receiver` de outra biblioteca (Heltec ESP32 Dev-Boards) **não funcionará**; a menos que se ajuste os parâmetros de configuração dos transceptores. Pois é justamente o que faremos nesta prática! E melhor ainda, será possível fazer uma avaliação dos valores de RSSI e SNR num exemplo prático que ilustra o poder de penetração em estrutura predial da modulação LoRa. 

![Figura_2_20](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_20.jpg) 

Figura_2_20 Maquete e transceptores da experimentação

É enviada uma mensagem (número de um contador - 2 bytes) a cada 30 segundos. A potência do transmissor foi setada em 17 dBm, utilizando-se as antenas Rx e Tx originais, e demais: SF11-BW125-CR4/5. De modo a efetivar os ajustes de parâmetros necessários no transmissor (Tx) e receptor (Rx), realizamos  a inserção no `void setup()` das _sketchs_ das seguintes linhas de comando, devidamente parametrizadas.

```
...
 LoRa.setTxPower(17);            // (0x09) TX potência em dB, 17 is default (0-20 dBm)
 LoRa.setCodingRate4(5);         // (0x1D)[3-1] suporta valores entre 5-8 (4/x, sendo 4/5 é o padrão, representado por 001)
 LoRa.setSignalBandwidth(125E3); // (0x1D)[7-4] suporta valores: 7.8E3, 10.4E3, 15.6E3, 20.8E3, 31.25E3, 41.7E3, 62.5E3, 125E3, 250E3
 LoRa.enableCrc();               // (0x1E)[2] trata-se de RX. Este é o padrão. Alternativa é "LoRa.enableCrc();" 
 LoRa.setSpreadingFactor(11);    // (0x1E)[7-4] suporta valores entre 6-12 , caso 6 deverá ser utilizado implicit header mode (7 default)
 LoRa.setPreambleLength(8);      // (0x20)(0x21) suporta valores entre 6-65535
 LoRa.disableInvertIQ();  
 LoRa.enableInvertIQ();          // (0x33)[6:RX][0:TX](0x3B) Padrão GW (permite o ponto-a-ponto). Alternativa é "LoRa.enableInvertIQ()" próprio dos Nodes 
 LoRa.setSyncWord(0x34);         // (0x39) abrange de 0-0xFF, default 0x12, TTN is 0x34
```

Andar|SF8-BW125-CR4/5|SF11-BW125-CR4/5|SF11-BW500-CR4/5|SF11-BW500-CR4/8
---|---|---|---|---
25||RSSI: -121; SNR: 9.25||
24||RSSI: -109; SNR: 9.00||
23||RSSI: -109; SNR: 9.50||
22||RSSI: -132; SNR: 9.75||
21||RSSI: -122; SNR: 9.25||
20||RSSI: -137; SNR: 9.25||
19||RSSI: -129; SNR: 9.75||
18||RSSI: -130; SNR: 9.50||
17||RSSI: -125; SNR: 10.00||
16||RSSI: -132; SNR: 9.25||
15||RSSI: -129; SNR: 9.00||
14||RSSI: -144; SNR: 9.50||
13||RSSI: -132; SNR: 8.75||
12||RSSI: -132; SNR: 9.25||
11||RSSI: -136; SNR: 9.50||
10||RSSI: -131; SNR: 9.75||
9||RSSI: -143; SNR: 9.75||
8||RSSI: -139; SNR: 9.00||
7||RSSI: -142; SNR: 9.00||
6||RSSI: -143; SNR: 9.25||
5||RSSI: -140; SNR: 9.00||
4||RSSI: -131; SNR: 9.00||
3||RSSI: -132; SNR: 9.00||
2||RSSI: -132; SNR: 9.00||
1||RSSI: -142; SNR: 9.75||
Térreo||RSSI: -137; SNR: 9.75||
Sub-1||RSSI: -143; SNR: 9.25||
Sub-2||RSSI: -138; SNR: 9.00||
Sub-3||RSSI: -136; SNR: 9.75||

A intenção foi boa: verificar a penetração do sinal. Mas a amostragem não apresentou claramente a tendência de RSSI e SNR (valores muito flutuantes), conforme o incremento de barreiras (pisos entrepostos entre Tx e Rx). Os resultados de SNR, inclusive, aparentou "descalibragem". Creio que deva ser necessário um refinamento no programa de modo a se obter uma amostragem mais significativa por ponto (mínimo 10 registros para calcular a média) e, também, o computo das mensagens perdidas, uma vez que foi observado esta anomalia nos subsolos. Esta experiência prática carece de uma revisita e remodelagem.   

***
Para finalizar o capítulo segue minha opinião (🤦‍♂️); portanto, sujeita à chuvas e trovoadas. O ESP32 é um microcontrolador fantástico com uma "infinidade" (menos ... menos) de recursos e se presta muito bem para uma primeira prototipagem de uma ideia ou modelar uma solução IoT (PoC - Prova de Conceito). Agora, a menos que seja uma solução local e pontual, não faz sentido concebê-lo como plataforma para desenvolver um MVP (Produto Viável Mínimo) pelas seguintes razões: (i) primeiro por conta do custo; e (ii) conforme falo brincando, "[é um canhão para matar uma mosca](https://randomnerdtutorials.com/projects-esp32/)". Procure ou desenvolva o seu "mata mosca" (produto específico), não esquecendo das etapas de certificação e homologação no seu projeto, caso vislumbre lançar no mercado (aplacar um desafio que pode ser solucionado por meio do potencial de IoT). 

Valeu ... vamos partir com vontade para o [próximo capítulo](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/wiki/Cap%C3%ADtulo_03-LoRaWAN-MAC) que irá tratar da integração de alguns sensores&atuadores aos dispositivos e, principal, começaremos a escalar mais um degrau rumo ao conhecimento sobre LoRa&LoRaWAN. 