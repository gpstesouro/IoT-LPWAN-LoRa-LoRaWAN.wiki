***
# 2. CONCEITOS BÁSICOS

>“Se seus **sonhos** estiverem **nas nuvens**, não se preocupe, pois eles estão no lugar certo; **agora construa os alicerces**.”

**Este capítulo tratará dos conceitos teóricos básicos para compreensão dos parâmetros de configuração para efetivar as transmissões das mensagens via rádio ou transceptor**. Vamos iniciar pelo alicerce da nossa estrutura.

![Figura_2_1](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_02/Figuras/FIGURA_2_1.jpg) [Figura_2_1 - Estrutura de camadas de protocolos]

LoRa™ é uma sigla derivada da abreviatura de Long Range (longo alcance) e trata-se de uma tecnologia sem fio proprietária da empresa Semtech que se utiliza da técnica de modulação denominada espalhamento espectral de chirp (_Chirp Spread Spectrum_, CSS), atuando na camada física. 

Já LoRaWAN, é algo diferente apesar de complementar, diz respeito a parte da camada lógica e trata-se de um protocolo de controle de acesso ao meio (_Media Access Control_, MAC), sendo assunto para o próximo capítulo.

***
## 2.1. MODELOS DE TRANSCEPTORES LoRa

***
## 2.2. PARÂMETROS DE CONFIGURAÇÃO

É interessante a clara percepção que **ao lidarmos com LoRa estamos operando equipamentos rádio**, isto implica que transmissor e receptor, obrigatoriamente, precisam estar na mesma sintonia; ou seja, os parâmetros de configuração devidamente combinados para o estabelecimento da comunicação. É justo sobre estes ajustes de configuração dos parâmetros que trataremos nos próximos tópicos.

Como vamos destrinchar os parâmetros de configuração de um transceptor (_transceiver_), a fonte de informação mais indicada é o [SX1276-7-8-9 _datasheet_](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE) do modem. 
  
🤲 **TAREFA:** acesse o link do [_Datasheet_](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE), percorra até página 90 e observe na Tabela 41 (Resumo dos Registradores) as seguintes linhas de endereço (Address): 0x01, 0x09, 0x1D, 0x1E, Ox20, 0x33 e 0x39. 🤲 Estes registradores tem relação direta com o conteúdo a seguir.

```
 Modulação (FSK ou LoRa)         ////// (0x01) FSK ou LoRa
 LoRa.setTxPower(17);            ////// (0x09) TX potência em dB, 17 is default (0-20 dBm)
 LoRa.setCodingRate4(5);         ////// (0x1D)[3-1] suporta valores entre 5-8 (4/x, sendo 4/5 é o padrão, representado por 001)
  LoRa.setSignalBandwidth(125E3);////// (0x1D)[7-4] suporta valores: 7.8E3, 10.4E3, 15.6E3, 20.8E3, 31.25E3, 41.7E3, 62.5E3, 125E3, 250E3
  LoRa.enableCrc();              ////// (0x1E)[2] trata-se de RX. Este é o padrão. Alternativa é "LoRa.enableCrc();" 
  LoRa.setSpreadingFactor(10);    ////// (0x1E)[7-4] suporta valores entre 6-12 , caso 6 deverá ser utilizado implicit header mode (7 default)
  LoRa.setPreambleLength(8);      ////// (0x20)(0x21) suporta valores entre 6-65535
  LoRa.disableInvertIQ();         ////// (0x33)[6:RX][0:TX](0x3B) Padrão GW (permite o ponto-a-ponto). Alternativa é "LoRa.enableInvertIQ()" próprio dos Nodes 
  LoRa.setSyncWord(0x34);         ////// (0x39) abrange de 0-0xFF, default 0x12, TTN is 0x34
```
***
### 2.2.1 Faixas de Frequências

***
### 2.2.2. Interface de Comunicação

***
### 2.2.3. Modulação

***
### 2.2.4. Fator de Espalhamento (_Spreading Factor_, SF)

***
### 2.2.5 Largura de Banda (_Bandwitch_, BW)

***
### 2.2.6. Taxa de Correção de Erro (_Error Correction Rate_, CR)

***
### 2.2.7. Taxa de Dados (_Data Rate_, DR) ou _Bit Rate_ (bps)

================
ATENTO
Verificar o que é parâmetro LoRA e parâmetro LoRaWAN

***
### 2.8.1 TAXA DE DADOS AJUSTÁVEL (_Adaptive Data Rate_, ADR)

***
INDICADOR DE INTENSIDADE DO SINAL RECEBIDO (_Received Signal Strength Indication_, RSSI)

***
RELAÇÃO SINAL-RUÍDO (_Signal-to-Noise Ratio_, SNR) 

***
Ciclo de ocupação do canal (Duty Cicle)

***
Invert IQ. 

***
Preamble Length (Comprimento do Preambulo)
***
Sync Word (palavra de sincronismo). Pode fazer as vezes de ID da rede, de modo que apenas as mensagens dos dispositivos configurados com a mesma “palavra de rede” sejam consideradas.
***
Payload
***
CRC (Cyclic Redundancy Check – Verificação Cíclica de Redundância) 
===========================================================================

***
## 2.3.


***
## 2.4. PRÁTICA



