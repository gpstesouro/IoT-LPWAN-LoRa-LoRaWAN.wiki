***
# 4. GATEWAYS ou CONCENTRADORES

> _“Aquilo que você FAZ fala tão alto ... que não consigo escutar o que você me diz.”_ _RALPH WALDO_

Mas antes de iniciarmos preciso apresentar uma visão realista (🤦‍♂️) e uma rápida revisão sobre alcance e capacidade de transmissão de dados. Diferentemente de alguns, não fico confortável ao fazer um paralelo entre conectividade LoRa&LoRaWAN com a rede de telefonia celular. Prefiro compará-la a um Wi-Fi "franzininho", em termos de taxa de transferência. 

Caso se liberte para imaginar (licença poética e artística), vem comigo: 
1. as transmissões precisam ser [enxutas](https://avbentem.github.io/airtime-calculator/ttn/au915): (i) nem sonhar em transportar carga pesada (estreita largura de banda [BW] e minúsculo _throughput_: 0,3-50 kbps) e trate de otimizar o _payload_; (ii) o _uplink_ não deve durar mais de 400 ms (_airtime_); e (iii) exemplificando, alcançado o limite _dwell time_ (0,4 seg), é recomendado respeitar um delay MÍNIMO de 39,6 seg entre _uplinks_ consecutivos, de modo a cumprir um _duty cycle_ do espectro de 1% (apesar da LoRa Alliance não limitar _duty cycle_ para [US915/AU915](https://lora-alliance.org/wp-content/uploads/2021/05/RP002-1.0.3-FINAL-1.pdf), cabe dar uma interpretada no item 10.2.5 do [Ato 14448](https://informacoes.anatel.gov.br/legislacao/atos-de-certificacao-de-produtos/2017/1139-ato-14448), 04-Dez-17, da ANATEL); 
2. "capaz" de alçançar longas distâncias (no limite da "sorte", com visada direta, sem apelar a um balão e sem jetom de potência, assemelha-se ao "maratonista" de 42,195 Km). Mantenhamo-nos distantes da teoria de propagação, mas responda-me duas perguntas: (i) qualquer um corre uma maratona; e (ii) qualquer disposição transmissor/receptor alcança esta distância olímpica. Pois então, no dia-a-dia, pé no chão, é razoável afirmar: **ambiente urbano alcança 2-5 Km; e rural até 10-15 km**; e 
3. consome pouquíssima energia, em compensação, deixa a desejar em termos de latência (principalmente, caso sua demanda exija mensagens _downlink_). Há possibilidade de mensagens bidirecionais, porém a solução foi concebida (classe A, lembra) para uma maior carga de mensagens _uplink_ (do dispositivo para a aplicação). Caso empregue dispositivos setados na classe B e C, minimiza a latência em detrimento do aumento de consumo de energia.

Deixo aqui meu toque pessoal, registrando o que acho sobre alcance e limitação LoRa; uma vez que ouço alarde sobre alcances recordes (exceções) ou envio de arquivo-imagem (destoa da finalidade - colher dados de sensores/atuadores), obtidos fora das "condições normais de temperatura e pressão" (CNTP) e, portanto, tratando-se de resultados improváveis de serem - normalmente - reproduzidos.

Já esclarecido o raio de cobertura, agora falemos sobre **Gateways (GW)**. O desenvolvimento deste capítulo percorrerá - mais ou menos - o checklist de perguntas clássicas que capitaneiam um plano de ação: **5W2H** (When, Where, What, Why, Who, How much and **How**).            

***
## 4.1. O QUE faz e PORQUE empregar um gateway?

De um lado tem-se os dispositivos com os pacotes RF (LoRa PHYsical) trafegando por intermédio da  modulação LoRa ("primo pobre") e do outro lado o mundo Internet - IP ("primo rico"). O gateway faz a ponte (_bridge_) entre os dois lados, da maneira mais transparente possível (não posso omitir, faz a deteção/tentativa de correção de erro CRC - _Cyclic Redundancy Check_). 

Na verdade, na verdade ... além da verificação CRC, o gateway agrega ao pacote LoRa PHY (data payload) alguns [metadados](https://github.com/Lora-net/packet_forwarder/blob/master/PROTOCOL.TXT), tais como: lsnr, rssi, datr (datarate), freq, chan, etc.

[Logger](https://www.gpstesouro.com/wp-content/uploads/2025/01/gateway_fig01.jpg)

A figura acima trata-se de um trecho de "relatório de log" expedido pelo gateway e, geralmente, apresentado no console para análise e debug da operação. Neste ponto é didático fazermos uma experiência, observe a última linha da figura. Navegue até o [site](https://lora-packet.vercel.app/): (i) copie <ctrl+c> o valor (em negrito - Base64) de "data":"**QPZfHwGCAQADBwy2Lb/q8NOzYbuKwT3tj5g=**"; (ii) volte ao site "Packet Decoder" e cole <ctrl+v> no primeiro campo "Lora Packet (hex-encoded or Base64)"; e (iii) tecle o botão azul <Decode> para observar o pacote parcialmente decodificado resultante. 

:fire: **IMPORTANTE** depreender do resultado do site, em **FRMPayload** consta a informação de fato, no formato Hexa e, ainda, criptografada. Quais chaves são necessárias para decriptografar? (i) **AppSKey**: confidencialidade e (ii) **NwkSKey**: integridade. Sem estar de posse destas chaves, não se conhece o conteúdo da mensagem. Resta também esclarecer e não confundir, existem chaves da mensagem (AppSKey e NwkSKey) e outras credenciais - melhor dizer tokens - do _client-gateway_ (API keys: {tc,cups}.{uri,trust,key,crt}); sendo que estas últimas autenticam o gateway junto ao servidor de rede (LNS), de modo a validar o trâmite das mensagens (ou pacotes) e outras transações.

Tudo bem, mas ainda não respondeu explicitamente, **porque se emprega o Gateway?** No caso específico LoRa&LoRaWAN, o GW se encarrega de tirar proveito do que há de melhor de cada lado, agregando as potencialidades do:
* **lado A** (_last mille_): dispositivos não possuem IP (_overhead_ "pesado" para o meio rádio), juntamente com as propriedades inerentes à técnica de modulação LoRa, propiciam as benesses LPWAN (baixo consumo e longo alcance - dentro da realidade). No-IP - não é uma "regra de ouro" - há esforços no sentido de haver mudanças no fronte (~~6LoWPAN~~, ~~RoHC~~, [SCHC](https://blog.semtech.com/interoperability-of-smart-metering-data-with-use-of-standards-is-the-new-rule-in-european-union) - a pronúncia é "chic"); e
* **lado B** (_backhaul_): por intermédio do protocolo LoRaWAN, a Internet faz a "mágica" de roteamento das mensagens rádio (_data payload_) até o destino final e vice-versa. 

***
## 4.2. AONDE o GW se encaixa na cadeia de conectividade?

Um aspecto interessante numa rede LoRA&LoRaWAN é que se trata de um ecossistema, onde cada elemento tem sua função precípua.

* Sensor/atuador
* Microcontrolador/transceptor
* **Gateway**
* Plataforma de serviço
* Aplicação 

Baseio-me numa figura que apelidei de [**"IoT - do alfinete ao foguete"**](https://miro.com/app/board/uXjVM3FVFmA=/). Na minha visão, o gateway promove a transição de um meio físico (hardware/rádio que é um tanto analógico) para outro lado (Internet, cujo DNA é digital).

["IoT - do alfinete ao foguete"](https://www.gpstesouro.com/wp-content/uploads/2025/01/gateway_fig02.jpg)

***
## 4.3. QUANTO (quais) são as possibilidades e/ou diferenciais (além de _indoor_ ou _outdoor_) dos gateways disponíveis no mercado?

Há muitos fabricantes de **gateways LoRa** no mercado, segue alguns: 

  - [Radioenge](https://www.radioenge.com.br/produto/gateway-lorawan/), módulo vai "espetado" num Raspberry Pi
  - [Khomp](https://www.khomp.com/iot/pt/tecnologia/lora/) é o mais próximo de um produto nacionalizado
  - [Laird/Ezurio](https://www.ezurio.com/iot-devices/lorawan-iot-devices) Sentrius RG1xx, solução Trinopolo na minha [cidade](https://www.thethingsnetwork.org/community/caxias-do-sul/)
  - [Multitech](https://multitech.com/all-products/lorawan-devices/lorawan-gateways/)
  - [Tektelic](https://tektelic.com/products/gateways/)
  - [Kerlink](https://www.kerlink.com/iot-solutions/iot-gateways/wirnet-outdoor-lorawan-gateways/)
  - [Browan](https://www.browan.com/products/LoRaWAN-Gateways/)
  - [Milesight](https://www.milesight.com/iot/?_gl=1*hbvxsk*_up*MQ..*_gs*MQ..&gclid=CjwKCAiAp4O8BhAkEiwAqv2UqISxaCzONuLCJdKufPsX-sPASUu3jjmXH8N32oNcFP1TAD10vvQFIBoCavsQAvD_BwE#lorawan-gateway)
  - [IoT-Labs](https://iot-labs.io/ecossistema-lorawan/gateways/), repositório de gateways mais usuais no Brasil
  - [Semtech-LoRa-Catalog-Filter](https://semtech.my.site.com/ldp/ldp_catalogResult?Category=Hardware&strUser=--None--) (Solution Type: Hardware, Hardware Options: Gateways, Region Supported: Australia)

Os diversos fabricantes/modelos dispõem de características particulares que o tornam mais apropriados, conforme os requisitos necessários (indoor, outdoor, protótipo, region, número de canais, LBT - Listen Before Talk, homologação ANATEL, etc). Em todos os casos, as seguintes considerações principais devem nortear a escolha do gateway: 
1. o tipo de ***Packet Forwarder*** suportado pela plataforma de serviço a ser adotada. A plataforma também é chamada ***LNS - LoRaWAN Network Server***, para citar algumas: TTN/TTS/TTI, ChirpStack, Actility LRR, LORIOT, AWS, Senet;
2. o nível de "segurança _versus_ complexidade" necessário para o projeto (UDP ou TCP; LNS ou CUPS); e
3. especificidades de configuração (sysfs/libgpiod; SPI/USB/NET; GPS or not; pin RESET; _Beacon_; ADR - Adaptive Data Rate). Não esquenta se alguns destes termos ficarem "no limbo", tratam-se de especificidades.

Tipos de PACKET FORWARDER:
- **[UDP Packet Forwarder](https://github.com/Lora-net/packet_forwarder/blob/bd3bcde88b87e3f4fcf278fca4ecd1be96fb2f7c/basic_pkt_fwt/PROTOCOL.TXT)** da Semtech, este foi o protocolo pioneiro (2013) e tornou-se o mais popular. Atualmente, é um protocolo em obsolescência por conta de limitações na transmissão de dados _uplink_ e _downlink_ e, também, negligenciar algumas questões de segurança.  
- **[LoRa Basics Station (LBS)](https://doc.sm.tc/station/#)**, lançado em 2019, é a evolução do Packet Forwarder da Semtech. Oferece diversos recursos adicionais: WSS (_Web Socket Secure_), TLS, CUPS, _gateway software update_, _time synchonization_, _gateway management_, etc. Com estes recursos, uma variedade de operações de implantação, configuração, gerenciamento e inspeção podem ser realizadas - remotamente - com segurança.
- **Soluções proprietárias**: (i) Laird Sentrius (Forwarder: [Senet DEV e Senet RAN](https://connectivity-staging.s3.us-east-2.amazonaws.com/2020-03/CS-GUIDE-RG1xx%20v4_0.pdf)); (ii) Actility [(ThingPark`s Long Range Relay - LRR)](https://docs.thingpark.com/thingpark-enterprise/latest/docs/user-guide/base-stations/connect-new-base-station/); (iii) LORIOT [(LoRaWAN Gateway Software)](https://docs.loriot.io/download/attachments/6032535/Whitepaper%20-%20LORIOT%20LoRaWAN%20Gateway%20Software%20vs.%20LoRa%20UDP%20Packet%20Forwarder.pdf?download=true); (iv) ... ...

É interessante registrar que os gateways, mais especificamente a sua interface ```eth0```, dispõem de um endereço MAC (_Media Acess Control_) de rede. Este endereço é composto de 6 bytes - em hexadecimal - separados por dois pontos, tal como: DC:A6:32:33:C4:AA (fictício). Pois bem, geralmente, se faz uma composição com o endereço MAC para chegar ao GATEWAY_EUI (8 bytes) do gateway: DC:A6:32:**FF:FE**:33:C4:AA. 

Tal procedimento é uma recomendação, de modo a minimizar a ocorrência de duplicidade do ID gateway (GATEWAY_EUI), o que iria gerar um alerta de erro na rede LoRaWAN. Como o endereço MAC carrega uma identificação do fornecedor [(_Organizationally Unique Identifiers_ - OUIs)](https://svn.nmap.org/nmap/nmap-mac-prefixes) nos três primeiros bytes (DCA632 Raspberry Pi Trading), é possível ter uma pista do fabricante do equipamento.

Cabe acrescentar uma "colinha", caso se depare com a classificação dos gateways por MODEL (SX1301, SX1302, SX1303 ou SX1308) ou DESIGN (V2, PICOCELL ou CORECELL): 
- V1 (SX1301); 
- **V1.5** (SX1301 + FPGA para LBT); 
- **V2** (2x[SX1301/1308] + FPGA + DSP for fine-time stamping - SPI); 
- V2.1 (em desenvolvimento, LR-FHSS capability)
- **PICOCELL** (SX1301/1308 - USB); 
- **CORECELL** (SX1302/1303 - SPI e USB); e 
- 2G4 (SX1280).

Aproveitando o tópico é usual a pergunta: **quantos devices um gateway é capaz de atender?** Lá no início qualquer número era número - principalmente, por parte dos vendedores - e tinham pessoas falando de boca cheia em 10.000 dispositivos. Sempre achei uma falácia e minha "linha de corte" (🤦‍♂️ chute) sugeria uns 1.000 dispositivos. Caso queira métricas concretas, foi realizado um [estudo acadêmico (simulação)](https://wiki.sj.ifsc.edu.br/images/9/9d/TCC_71_VICTOR_CESCONETTO_DE_PIERI.pdf) sobre o assunto, com os fundamentados "DEPENDE" para chegar a resposta.

***
## 4.4. QUEM é o responsável por manter a operacionalidade do gateway?

O ideal é que se tenha de modo distinto pessoas assumindo a função: (i) de **proprietário**, e (ii) de **responsável técnico** pelo GW. No entanto, na maioria dos casos, é incumbência da mesma pessoa. 

No próximo capítulo, vamos destrinchar a infraestrutura da rede LoRaWAN (_LNS - LoRaWAN Server Network_ ou plataforma de rede). Por agora, precisamos discernir: rede pública (envolve "operadora"), rede privativa e rede híbrida.

___               | Pública (public-access) | Privativa (private-use) | Híbrida
:---              |:---:    |:---:    |:---:
Assinatura ($)    | Custo anual por dispositivo  | Sem assinatura                       | Registro no LNS
Infraestrutura ($)| Incluso na assinatura        | Investimento inicial (GW e LNS)      | GW
Competência (CHA) | Gerenciado pela operadora    | Instalação, adm e manutenção (Infra) | Configurar e operar GW
Cobertura         | Depende da operadora         | Otimizado para solução local         | Possível aproveitar integrações
Uplink            | Limitado conforme contrato   | Ilimitado, dentro duty-cycle         | Depende da política do LNS
Downlink          | Limitado conforme contrato   | Ilimitado, dentro duty-cycle         | Depende LNS 
Exemplo           | [Plataforma KORE (EveryNet)](https://br.korewireless.com/blog/conhe%C3%A7a-a-rede-lorawan)| [The Things Industries (TTI)](https://www.thethingsindustries.com/stack/plans/)|[The Things Network (TTNv3 or TTS-CE)](https://console.cloud.thethings.network/)

Resumidamente:
- se você optar pela **rede pública**, foque no dispositivo e administre a assinatura anual.
- caso opte pela **rede privativa**, seus gateways devem ser mantidos operacionais e você deve administrar o servidor, hospedado em sua instalação local (LNS _on premises_ ou _open source_). Segundo os gurus, a "bola de cristal - 2025" aponta pra cá ... ([LPLAN](https://www.rcrwireless.com/20241204/reader-forum/lpwan-things-industries-2025)).
- ainda, se a opção foi por **rede híbrida**, seu GW deve estar configurado e conectado à Internet, de modo a trafegar dados com o LNS hospedado na nuvem, ao qual você é registrado. Esta opção engloba as redes comunitárias.

***
## 4.5. COMO podemos implementar uma solução?

Chegou a hora "H" ... mão na massa. [How, how ... how, how?](https://www.youtube.com/watch?v=My8n1z29PTc)
 
Como numa "receita de bolo" vamos ter que organizar os ingredientes sobre a mesa, executar algumas tarefas preliminares (de configurações) e seguir o passo a passo. Vai dar um suadouro (🤦‍♂️) mas persista. A coisa funciona!

Nossa **lista de material e ferramental** será a seguinte:

* [Raspberry pi 4 - modelo B com 4GB de RAM](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/);
  - siga as instruções oficiais [(Getting started)](https://www.raspberrypi.com/documentation/computers/getting-started.html) para criar o cartão SD, utilizando [Raspberry Pi Image](https://www.raspberrypi.com/software/) (Device: Raspberry Pi 4, OS: Raspberry Pi OS (64-bit)); 
  - :fire: **IMPORTANTE**: toda vez que for observado o carácter dólar ```$ ...``` a frente de um comando, fica implícito que se está acessando o console da máquina _host_ do gateway via SSH (Secure Shell) ou local; 
  - habilite pelo ```$ sudo raspi-config``` :
    - [3] Interface Options -> [I1] SSH, [I4] SPI, [I6] Serial Port -> Yes (enable)
    - [6] Advanced Options  -> [A1] Expand Filesystem -> Yes (enable)
  - execute o comando ```$ ifconfig eth0 | grep ether``` e anote a sequência de 6 bytes (em Hexa):
    - Exemplo: dc:a6:32:33:c4:aa (anote o seu respectivo resultado para ***compor*** o GATEWAY_EUI) 
  - uma vez que a prática ajuda, sugiro algumas experimentações com comandos SHELL direcionados ao nosso intento:
    - ```$ cat /proc/cpuinfo | grep Model```, mostra o modelo do seu RPi [(processador)](https://www.raspberrypi.com/documentation/computers/processors.html)
    - ```$ cat /etc/os-release```, mostra a [versão Debian (Sist Oper)](https://www.monolitonimbus.com.br/wp-content/uploads/2015/08/debian_toystory.png.webp) que está instalado no RPi;
    - ```$ cat /sys/class/thermal/thermal_zone0/temp```, dividindo o valor por 1000, resultará na temp(ºC) da CPU do RPi
    - ```$ ls /sys/class/gpio```, mostra os gpiochip*: ```gpiochip512 gpiochip570``` ;
    - ```$ sudo cat /dev/ttyS0```, caso disponha de GPS, observe a sentença GGA - [NMEA](https://shadyelectronics.com/gps-nmea-sentence-structure/)
    - ```$ pinout``` [(pinout.xyz)](https://pinout.xyz/)
    - ```$ raspi-gpio help```, ```$ raspi-gpio get 7-11```, está sendo descontinuado (em obsolescência) 
    - ```$ gpio readall ```
    - ```$ gpiodetect```, ```gpiofind```, ```gpioget```, ```gpioinfo```, ```gpiomon```, ```gpioset``` [(estudar)](https://www.embeddedpi.com/documentation/gpio/migrating-scripts-from-sysfs-gpio-to-pinctrl-or-libgpiod-on-raspberry-pi)
    - ```$ ls /dev/*spi*```, sendo desejável como resposta, pelo menos: ```/dev/spidev0.0```. 
    - :fire: **IMPORTANTE**: nosso RPi e módulo GW se comunicam via serial SPI (MISO, MOSI, CLK e SS), pino RESET e, alguns casos, serial UART para ler o GPS. Não se embaralhe, no lado do RPi, há dois modos de se referir aos pinos: número do pino (posição física) e GPIOx ("apelido" da posição). Veja na figura abaixo, o pino 26 (posição) tem o apelido GPIO7.
    - :fire: **IMPORTANTE**: sei ... você tentou <ctrl+c> e <ctrl+v> para carregar o comando para tela de console SSH e não "funfou". Tente <shift+insert> no lugar do <ctrl+v>.

* [Gateway LoRaWAN - Radioenge RD43HATGPS](https://www.radioenge.com.br/produto/gateway-lorawan/);
  - ATENÇÃO: após ```$ sudo shutdown now``` (desligar o RPi4), encaixe a placa RD43HAT no Raspberry;
  - NÃO ESQUEÇA de conectar as antenas (LoRa e, se for o caso, receptor GPS);
  - APÓS todas as conexões verificadas e reverificadas ... religue o Raspberry; 
  - a comunicação (SPI, GPS e Reset) entre o RPi e módulo GW[Radioenge] se dará por intermédio dos seguintes pinos:

RaspberryPi4 - PINO                   |[RD43HATGPS](https://www.radioenge.com.br/wp-content/uploads/2021/08/manual-tecnico-lorameshgateway-rev4.pdf) |([iC880A](https://lora-alliance.org/wp-content/uploads/2019/09/iC880A_Datasheet_V1_1.pdf)) |{[RAK831](https://learn.pi-supply.com/make/getting-started-with-the-rak831-lora-gateway-and-raspberry-pi/)} | Descrição 
:---:                                 | :---:      |:---:       |:---:             |:---      
**6-9-14-20-25-30-34-39**             |[1]-[2]     |(22)        |{3}               |Ground     
**2-4**                               |[3]-[4]     |(21)        |{1}               |Power 5V 
[**26**-GPIO7] (**22**-GPIO25){**11**-GPIO17}|[5]         |(13)        |{19}              |Reset-GPIO7     
{[(**23**-GPIO11)]}                   |[6]         |(14)        |{18}              |SPI0 SCLK   
{[(**21**-GPIO9)]}                    |[7]         |(15)        |{17}              |SPI0 MISO      
{[(**19**-GPIO10)]}                   |[8]         |(16)        |{16}              |SPI0 MOSI      
{[(**24**-GPIO8)]}                    |[9]         |(17)        |{15}              |SPI0 CE0       
[(**8**-GPIO14)]                      |[13]        |(25)        |{-}               |GPS UART TxD
[(**10**-GPIO15)]                     |[14]        |(26)        |{-}               |GPS UART RxD 
Observação                            |[915]       |(868)       |{433/470/868/915} |Freq. em MHz

Sempre confira PINOUT no respectivo datasheet: **Radioenge** RD43HAT/RD43HATGPS, **RAK** 831/833/2245/2246/2247/2287/5146, **Seeed** WM1302 e **IMST** WiMOD iC880A.

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2023/03/Raspberry-Pi-Pinout-Random-Nerd-Tutorials.png?quality=100&strip=all&ssl=1)

* Instalando o [docker & docker compose](https://docs.docker.com/engine/install/) no host
  ```ruby   
  curl -fsSL https://get.docker.com -o get-docker.sh
  sudo sh get-docker.sh
  sudo usermod -aG docker ${USER}
  newgrp docker
  sudo systemctl enable docker
  #Verificar se a instalação está efetivada 
  docker -v && docker compose version  #Em 2024-12-19, respectivamente, 27.4.1 e v2.32.1
  ```

* A nossa escolha a cerca do _LoRaWAN Network Server (LNS)_ recairá sobre a [_The Things Network (TTNv3)_](https://console.cloud.thethings.network/) e dentre os _clusters_ existentes escolheremos - por questão de proximidade - o [_North America 1_ (nam1 - Califórnia, USA)](https://nam1.cloud.thethings.network/console/).  Veja bem, não confundir :confounded:, uma coisa são os parâmetros regionais para definição do Plano de Freqüência (no nosso caso - Brasil, AU915); outra coisa :confused:, completamente diferente, é a escolha do local físico aonde o LNS da TTN está instalado e há intenção de criar uma conta para _login_. Portanto, faça o seu cadastro na _The Things Network_, escolhendo o cluster mais recomendado frente à localização (distância física) dos seus gateways/devices, e anote o ID para login: **"e-mail" e "senha"**. 

Agora estamos prontos para trilhar o **passo a passo**.

* Liberar o pino GPIO7, atuando no arquivo de configuração (/boot/firmware/config.txt)
  - Para tanto, execute os seguintes comandos:
    - ```$ cd /boot/firmware```
    - ```$ sudo vi config.txt```
         ``` ruby
             i                    #habilita a edição do arquivo
             dtoverlay=spi0-1cs   #acrescente esta expressão ao grupo [All], bem no final do arquivo
             <ctrl+c> :wq         #sai do modo edição e salva
         ```
    - ```$ cat config.txt```, verifique a alteração no arquivo "config.txt"

* Montar o container [basicstation](https://github.com/xoseperez/basicstation-docker)

  - Lá encima fiz referência a uma receita de bolo, cometeu ledo engano quem pensou que eu estava brincando. Pois agora iremos preparar a nossa receita "secreta" (arquivo ```docker-compose.yml```) e colocar o bolo no forno. Opa, tudo isto pra dizer: **vamos colocar o Docker para fazer o serviço pesado**.
    - ```$ mkdir basics_station && cd basics_station```     
    - ```$ touch docker-compose.yml```
    - ```$ vi docker-compose.yml```
         ```ruby
            i                       #habilita a edição do arquivo
            #############################
            ######## COMEÇA AQUI ########
            ##Gateway (GW) LoRaWAN - Radioenge RD43HATGPS
            ##https://github.com/xoseperez/basicstation-docker
            services:

              basicstation:
                image: xoseperez/basicstation:latest
                container_name: basicstation
                restart: unless-stopped
                privileged: true
                network_mode: host  ##required to read main interface MAC instead of virtual one
                
                environment:
                ##configurações recomendadas
                  MODEL: "SX1301"                 ##OBRIGATÓRIA##
                  TC_KEY: "NNSXS.JW............"  ##OBRIGATÓRIA##
                  TTS_REGION: "nam1"              ##opções (escolha LNS mais próximo ao GW): eu1, nam1 ou au1
                  DEVICE: "/dev/spidev0.0"        ##informar acelera a inicialização
                  RESET_GPIO: 7                   ##configure o pino RESET, conforme especificado - PINOUT do GW
                ##configurações especiais
                  USE_LIBGPIOD: 1                 ##[sysfs(0) + disable GPIO_CHIP] ou [libgpiod(1) + enable GPIO_CHIP]
                  GPIO_CHIP: "gpiochip0"          ##RPi4("gpiochip0") ou RPi5("gpiochip4")
                  HAS_GPS: 0                      ##GPS: [(0) + disable GPS_DEV] ou [(1) + enable GPS_DEV]   
                  #GPS_DEV: "/dev/ttyS0"           ##informa de qual interface ler as sentenças do GPS
                ##configurações opcionais
                  #TTS_USERNAME: "GW-......"     ##nome do usuário na TTS (Autorreconhece)
                  #GATEWAY_EUI: "DCA632........."  ##endereço MAC do GW (Autorreconhece)
                  #WHITELIST_NETIDS: "0x000013"    ##filtra (deixa passar) apenas NETIDS especificados (13 => TTN)
                  #WHITELIST_OUIS: "0xF80332"      ##filtra (deixa passar) apenas OUIS especificados (F80332 => Khomp devices)
            ######## TERMINA AQUI ########
            ##############################
            <ctrl+c> :wq            #sai do modo edição e salva
         ```
    - ```$ cat docker-compose.yml``` 
 
  - Ufa:
    - ```$ docker compose up``` 
![](https://www.gpstesouro.com/wp-content/uploads/2025/01/gateway_fig03.jpg)



* Passo final

  - Não se avexe, anormal seria não ter aparecido as mensagens de ERRO. Olhe de novo - logo acima - o arquivo ```docker-compose.yml``` e  o que você me diz das sequências de pontos ```.......```? São dados que não devem ser difundidos (chave TC_KEY) ou identificadores únicos do respectivo GW. Vamos focar somente na chave **TC_KEY** que é uma variável   ##OBRIGATÓRIA##.
 
  - Com sua conta (e-mail e senha) de acesso ao servidor ([TTN/TTS](https://console.cloud.thethings.network/)) faça o _login_.

    - registre o seu gateway na rede LoRaWAN TTS;
       - já dentro do console The Things Stack (TTS), clique no botão no canto superior esquerdo ```Gateways```   
       - na cor azul, a direita, há um botão ```+ Register gateway```. Clique nele.
       - preencha os campos do formulário, tomando como referência a figura abaixo:
       ![](https://www.gpstesouro.com/wp-content/uploads/2025/01/gateway_fig04.jpg)
  
    - crie, guarde e utilize a API Keys que autentica o gateway na LNS (TTS/TTNv3)
       - ainda na página referente ao gateway recém criado, selecione API Keys no menu no lado esquerdo
       - clique no botão ```+ Add API Key```, na cor azul, situado encima a direita 
       - selecione os botões de seleção ```Grant Individual rights```
         - ```Link as Gateway to a Gateway Server for traffic exchange ...```
       - clique em ```Create API key```, na cor azul, situado abaixo do formulário
       - :fire: **IMPORTANTE**: copie (<ctrl+c> ou clique o botão, destacado em vermelho) a API key apresentada na tela _popup_, pois precisaremos dela no próxima etapa
       ![](https://www.gpstesouro.com/wp-content/uploads/2025/01/gateway_fig05.jpg)
       - como estamos usando o protocolo LNS, cole <ctrl+v> a API key como valor de ```TC_KEY: "........"``` no arquivo ```/basics_station/docker-compose.yml```. Para tanto utilize o editor "nano" ou "vi", conforme já vimos acima.

    - Agora sim, _gran finale_:
      - ```$ docker compose up```, as linhas que seguem são mera diversão 
      - ```$ docker compose down``` 
      - ```$ docker compose up -d``` 
      - ```$ docker ps```
      - ```$ docker logs <CONTAINER-ID> --follow```   
     

***
## 4.6. Conclusão 

> "Navegar é preciso, viver não é preciso..."

Dizem as más línguas que esta frase prestava-se a afastar os marinheiros sem arrojo. Já as boas línguas, dizem que o ato de viver é uma aposta, por não haver garantia do amanhã; já o ato de navegar é uma ciência exata (envolve cálculos precisos: GPS, bússola, astrolábio, cartas náuticas). 

Independente da interpretação que mais lhe agrade aos ouvidos, fato é que os tempos mudam e não resta opção, a não ser nos adaptarmos.

Meu "navegar" inicial (2020) com o gateway LoRa foi com o ***UDP Packet Forwarder*** e, por um longo tempo pensava de modo equivocado: o ***LoRa Basics Station (LBS)*** não roda no Raspberry Pi com GW Radioenge. Até o dia (pelo final de 2024) que o RPi 4 começou a travar e não firmava o serviço LoRaWAN. 

Tentei retomar as mesmas pegadas mas surgiram novos obstáculos: (i) _deprecated_ ([obsolescência](https://dietpi.com/forum/t/sysfs-to-control-gpio-depracted-alternatives/20074/1)) wiringpi/raspi-gpio/**sysfs**, este último destacado em negrito, é utilizado e impacta na execução do script original ```./reset_lgw.sh start```; (ii) melhorias no RPi4 no que diz respeito a [múltiplas SPIs](https://blog.stabel.family/raspberry-pi-4-multiple-spis-and-the-device-tree/), sendo que a SPI0-CS1 calhou de cair justamente na GPIO7 (pino 26 - RESET do GW Radioenge); e (iii) LNS e/ou CUPS proporcionam outro patamar de segurança e gerenciamento para o GW; inclusive alternar dentre as [sub-bandas da region AU915](https://github.com/gpstesouro/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Ap%C3%AAndices/PlanoFreq_AU915x.pdf), diretamente, do console TTN/TTS.

Somado a estes desafios, que estavam me consumindo, deparo-me com uma solução que apresenta o protocolo LBS (_LoRa Basics Station_) confinado (sob comando e controle) num container. Não tive dúvida, me atirei em alto-mar e peguei uma nova onda. E você, resta alguma dúvida que - no próximo capítulo - o LNS rodará em Docker? Até aqui TTNv3/TTS nos serviu bem, mas o LNS [ChirpStack](https://www.chirpstack.io/) nos espera!

Ficaria cansativo :tired_face: estender este capítulo, mas pra quem ficou com gostinho de quero mais :yum: : (i) utilize "Secrets" para não explicitar as API keys no arquivo ```*.yml```; (ii) obtenha um grau ainda maior de segurança migrando para o protocolo CUPS; (iii) mergulhe nos [_parsers_ e _loggers_](https://github.com/xoseperez/packet-forwarder-loggers) para uma análise acurada da operação do gateway; e (iv) leia a documentação oficial [LoRa Basics Station](https://doc.sm.tc/station/). 

***
## 4.7. Referências

* Inspiração: https://github.com/xoseperez/basicstation-docker
* Outro modo: também é possível colocar o [UDP Packet Forwarder](https://github.com/RAKWireless/udp-packet-forwarder) para rodar num container. Só pra constar, ainda, não testei!
* Outra perspectiva: https://elcereza.com/gateway-lorawan-da-radioenge-tutorial-completo/
* Informação acrescida recentemete, ainda não fiz este curso LoRaWAN mas tá na minha mira:  https://pedrobertoleti.com.br/index.php/curso-de-conectividade-lorawan/