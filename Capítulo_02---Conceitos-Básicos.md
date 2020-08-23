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
Como vamos destrinchar os parâmetros de configuração de um transceptor (_transceiver_), a fonte de informação mais indicada é o [SX1276-7-8-9 _datasheet_](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE) do modem.   
**TAREFA:** acesse o link do [_Datasheet_](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE), percorra até página 90 e observe na Tabela 41 (Resumo dos Registradores) as seguintes linhas de endereço (Address): 0x00. 🤲 Estes registradores tem relação direta com o conteúdo a seguir.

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



