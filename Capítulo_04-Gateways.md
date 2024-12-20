***
# 4. GATEWAYS OU CONCENTRADORES

> “Aquilo que você faz fala tão alto, que não consigo escutar o que você me diz.” _RALPH WALDO_

Mas antes de iniciarmos preciso apresentar minha visão realista (🤦‍♂️) sobre alcance e capacidade de transmissão de dados. Diferentemente de alguns, não fico confortável ao fazer um paralelo entre conectividade LoRa&LoRaWAN com a rede de telefonia celular. Prefiro compará-la a um Wi-Fi "franzininho"; caso se liberte para imaginar (licença poética e artística), vem comigo: 
1. não transporta carga pesada (minúsculo _throughput_: 0.3-50 kbps); 
2. capaz de alçançar longas distâncias (no limite plausível, sem balão e sem jetom de potência, assemelha-se ao "maratonista" de 42.195 Km. Agora, no dia-a-dia urbano: 2-5 Km); e 
3. consome pouquíssima energia, em compensação peca em latência (principalmente, caso sua demanda exija mensagens _downstream_).

Agora que já deixei meu toque pessoal, reforçando meu sentimento sobre alcance e limitação LoRa, falemos sobre Gateways.

O desenvolvimento deste capítulo percorrerá (mais ou menos) o checklist de perguntas clássicas: 5W2H.

***
## 4.1. O QUE faz e PORQUE empregar um gateway?

De um lado tem-se os dispositivos com os pacotes RF (LoRa PHYsical) trafegando por intermédio da  modulação LoRa ("primo pobre") e do outro lado o mundo Internet - IP ("primo rico"). O gateway faz a ponte, da maneira mais transparente possível, entre os dois lados. Na verdade, ao pacote LoRa PHY (data payload) agrega-se alguns [metadados](https://github.com/Lora-net/packet_forwarder/blob/master/PROTOCOL.TXT), tais como: lsnr, rssi, datr (datarate), freq, chan, etc.

![](https://forum.rakwireless.com/uploads/default/original/2X/4/40a0d789cfb64a9fed2dc5a211acc77b6ab1753d.png)

Neste ponto é didático fazermos uma experiência. Copie <ctrl+c> o valor (em Base64) da chave "data":"**QPZfHwGCAQADBwy2Lb/q8NOzYbuKwT3tj5g=**" e observe nesse [site](https://lora-packet.vercel.app/) o pacote decodificado resultante. Em FRMPayload consta a informação (trecho negrito em Hexa) criptografada.

***
## 4.2. ONDE ele se encaixa na estrutura de conectividade?

***
## 4.3. QUANTO (quais) são as possibilidade e/ou diferenciais (indoor ou outdoor) dos gateways no mercado?

Há muitos fabricantes de gateways no mercado. Os diversos fabricantes/modelos dispõem de características particulares que o tornam mais apropriados, conforme os requisitos necessários (indoor, outdoor, protótipo, region, etc). Em todos os casos, as seguintes considerações principais devem nortear a escolha do gateway: 

1. o tipo de ***Packet Forwarder*** suportado, em consonância com o disponibilizado pelo ***LoRa Network Server*** (TTN/TTS/TTI, ChirpStack, Actility, AWS, Senet) a ser adotado;
2. o nível de segurança x complexidade necessária para a solução (UDP ou TCP, LNS ou CUPS);
3. especificidades de configuração (sysfs/libgpiod, SPI/USB/NET, GPS/not, pin RESET). 
 

Modos FORWARDER (Laird Sentrius RG1xx):
- Semtech UDP Packet Forwarder
- Semtech Basics Sation (SBS)
A LoRa Basics Station (LBS) aborda problemas que surgem quando os gateways operam em grande número em escala. Lançado em 2019, ele oferece uma variedade de recursos úteis além de seus dois protocolos. O **protocolo LNS** é o plano de dados primário, fornecendo um canal de comunicação bidirecional de baixa latência em WebSockets seguros. Aspectos de balanceamento de carga e gerenciamento de configuração centralizado são incorporados a este protocolo. Além disso, o LBS fornece gerenciamento de credenciais e interface de atualização de firmware por meio do **protocolo Configuration and Update Server (CUPS)** – uma transação HTTPS autenticada simples para fornecer credenciais de interface LNS e binários de firmware assinados. Com esses componentes básicos, uma variedade de operações de implantação, configuração, gerenciamento e inspeção podem ser realizadas com segurança sem a necessidade de interação física.
- Senet DEV Forwarder
- Senet RAN Forwarder

É interessante registrar que os gateways, mais especificamente a sua interface ```eth0```, dispõem de um endereço MAC (Media Acess Control) de rede. Este endereço é composto de 6 bytes - em hexadecimal - separados por dois pontos, tal como: F8:03:32:33:C4:AA (fictício). Pois bem, geralmente, se faz uma composição com o endereço MAC para chegar ao DevEUI (8 bytes) do gateway: F8:03:32:**FF:FE**:33:C4:AA. Tal procedimento é uma recomendação, de modo a minimizar a ocorrência de duplicidade do DevEUI, o que iria gerar um alerta de erro na rede LoRaWAN. Como o endereço MAC carrega uma identificação do fornecedor [(Organizationally Unique Identifiers - OUIs)](https://svn.nmap.org/nmap/nmap-mac-prefixes) nos três primeiros bytes (F80332 Khomp), é possível ter uma pista do fabricante do equipamento.

***
## 4.4. QUEM é o responsável por manter a operacionalidade do gateway?

***
## 4.5. COMO podemos implementar uma solução?

Chegou a hora boa ... mão na massa.
 
Como numa "receita de bolo" vamos ter que organizar os ingredientes sobre a mesa, executar algumas tarefas preliminares (de configurações) e seguir o passo a passo.

Nossa lista de material e ferramental será a seguinte:
* [Raspberry pi 4 - modelo B com 4GB de RAM](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/);
  - siga as instruções oficiais [(Getting started)](https://www.raspberrypi.com/documentation/computers/getting-started.html) para criar o cartão SD; 
  - habilite pelo ```$ sudo raspi-config``` :
    - [3] Interface Options -> [I1] SSH, [I4] SPI, [I6] Serial Port -> Yes (enable)
    - [6] Advanced Options  -> [A1] Expand Filesystem -> Yes (enable)
  - execute o comando ```$ ifconfig eth0 | grep ether``` e anote a sequência de 6 bytes (em Hexa):
    - Exemplo: f8:03:32:33:c4:aa (anote o seu respectivo resultado) 
  - como vamos lidar com RPi, façamos algumas experimentações com comandos interessantes:
    - ```cat /proc/cpuinfo | grep Model```, mostra o modelo do seu RPi [(processador)](https://www.raspberrypi.com/documentation/computers/processors.html)
    - ```cat /etc/os-release```, mostra o Sistema Operacional que está instalado no RPi;
    - ```sudo cat /dev/ttyS0```, caso disponha de GPS, observe as sentenças [NMEA](https://shadyelectronics.com/gps-nmea-sentence-structure/)
    - ```pinout``` [(pinout.xyz)](https://pinout.xyz/)
    - ```raspi-gpio help```, ```raspi-gpio get 7-11```, está sendo descontinuado (em obsolescência) 
    - ```gpio readall ```
    - ```gpiodetect```, ```gpiofind```, ```gpioget```, ```gpioinfo```, ```gpiomon```, ```gpioset``` [(estudar)](https://www.acmesystems.it/gpiod)
    - ```ls /dev/*spi*```, sendo desejável como resposta: ```/dev/spidev0.0 /dev/spidev0.1```
* [Gateway LoRaWAN - Radioenge RD43HATGPS](https://www.radioenge.com.br/produto/gateway-lorawan/);
  - encaixe a placa RD43HAT ao Raspberry;
  - NÃO ESQUEÇA de conectar a antena (LoRa e, se for o caso, receptor GPS);
  - a comunicação (SPI) entre o RPi e GW se dará por intermédio dos seguintes pinos:

RaspberryPi4 - PINO            |[Radioenge] | ([iC880a](https://lora-alliance.org/wp-content/uploads/2019/09/iC880A_Datasheet_V1_1.pdf))   | Descrição 
:---:                          | :---:      |:---:       |:---      
**6-9-14-20-25-30-34-39**      |[1]-[2]     |(22)        |Ground     
**2-4**                        |[3]-[4]     |(21)        |Power 5V 
[**26**-GPIO7] (**22**-GPIO25) |[5]         |(13)        |Reset-GPIO7     
[(**23**-GPIO11)]              |[6]         |(14)        |SPI0 SCLK   
[(**21**-GPIO9)]               |[7]         |(15)        |SPI0 MISO      
[(**19**-GPIO10)]              |[8]         |(16)        |SPI0 MOSI      
[(**24**-GPIO8)]               |[9]         |(17)        |SPI0 CE0       
[(**8**-GPIO14)]               |[13]        |(25)        |GPS UART TxD
[(**10**-GPIO15)]              |[14]        |(26)        |GPS UART RxD 
Observação                     |-           |Freq: 868 MHz|

* Instalando o [docker & docker compose](https://docs.docker.com/engine/install/) no host
  ```ruby   
  curl -fsSL https://get.docker.com -o get-docker.sh
  sudo sh get-docker.sh
  sudo usermod -aG docker ${USER}
  newgrp docker
  sudo systemctl enable docker
  docker -v && docker compose version  #Em 2024-12-19, respectivamente, 27.4.1 e v2.32.1
  ```

***
## 4.6. Conclusão 

***
## 4.7. Referências

* Interessante: https://tech-journal.semtech.com/expert-series-5-things-you-need-to-know-about-lorawan-based-gateways

