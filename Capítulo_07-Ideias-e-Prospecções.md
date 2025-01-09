***
# 7. IDEIAS E PROSPECÇÕES

>“Para prosperar num mundo com tantas forças atuantes vindas do futuro é preciso **estudar a História que ainda não aconteceu** mas que já está sendo tecida nos laboratórios dos grandes centros tecnológicos”.

**Este derradeiro capítulo almeja apresentar uma coletânea de ideias promissoras e prospecções que estão em ebulição no mercado de IoT**. Na verdade, este espaço, por enquanto, é um "rascunhão" a ser peneirado ao final do trabalho. 

Se você chegou até aqui é porque está querendo sempre mais e mais. Bem vindo ao **Labirinto do Saber**: "quanto mais se busca conhecimento, aumenta-se a percepção do quanto ainda se tem para aprender".

***
## 7.1. LoRaWAN ACADEMY

* Pois então, antecipando, de uma boa olhada no material educacional desenvolvido pela Semtech: [LoRaWAN Academy](https://lora-developers.semtech.com/resources/lorawan-academy/).

* Outra dica imperdível: livro-apostila [LoRa - LoRaWAN and Internet Of Things](https://www.univ-smb.fr/lorawan/en/free-book/) desenvolvido pela Université Savoie Mont Blanc.

* Pesquisa de artigos sobre o assunto __LoRa__: [IOPscience](https://iopscience.iop.org/nsearch?terms=lora&fbclid=IwAR37DowMtK9wPOVo7LvTyP3y79v8GaHYsif3xZNNuyN6QRL6ub2IEkT0Po4)


***
## 7.2. GEOLOCALIZAÇÃO 

[Geolocalização](https://www.loracloud.com/documentation/geolocation) utilizando LoRa&LoRaWAN
* https://www.semtech.com/products/wireless-rf/lora-transceivers/lr1110

* Bastante interessante acompanhar o esforço da vertical (nicho) de transporte para implantar IoT. No segmento de navegação, especialmente no que tange aos containers marítimos, este empenho vem sendo encabeçado pela [DCSA](https://dcsa.org/) (Digital Container Shipping Association), resultando em valorosos estudos: [Release_1](https://dcsa.org/wp-content/uploads/2020/09/DCSA-P2-Gateway-Connectivity-Interfaces-Standards_v1.0_FINAL.pdf) (LEIA e RELEIA!). Em razão das particularidades de casos de uso multimodal, a solução "desenhada" se apresenta bastante heterogênea e, necessariamente, redundante quanto às alternativas de conectividade (Celular [2G, 4G, LTE-M e NB-IoT], LoRaWAN [multiband], BlueTooth [BLE-2.4GHz com Mesh], RFID [UHF - ISO-10891] e NFC [13,56 MHz -ISM Band]). Também, [Release_2](https://dcsa.org/wp-content/uploads/2020/12/20201218-DCSA-P2-IoT-Release-2-v1.0_Final.pdf). Aguardando, [Release_3](). Partindo para uma perspectiva mais acadêmica, também vale a pena uma olhada neste [conteúdo](https://repositorio.iscte-iul.pt/bitstream/10071/20315/1/Master_Peiyao_Tang.pdf).

***
## 7.3. REDE MESH
É interessante que cada coisa fique muito bem definida. Concluímos que LoRa refere-se a modulação e LoRaWAN está associado ao protocolo. Pois então, **a rede mesh se encaixa como um híbrido topologia-protocolo**, bastante interesse, que pode ser implementada sobre LoRa ou outro rádio disponível no mercado. 

* https://www.univates.br/bdu/bitstream/10737/2742/1/2019MatheusGeorgeAbel.pdf  
* https://www.embarcados.com.br/webinars/redes-mesh-para-monitoramento-e-controle-de-sensores/
* https://www.queroautomacao.com.br/como-funciona-o-zigbee-bluetooth-ble-e-bt-mesh/

***
## 7.4. RTL-SDR
* https://www.youtube.com/watch?v=tpTaBlbcOAk
* https://myriadrf.org/news/lora-modem-limesdr/
* https://plutosdr.org/adalm-pluto-overview/


***
## 7.5. Novidades no mercado  ou fontes de informações de interesse
* https://tudosobreiot.com.br/agora-ficou-facil-chegou-a-conectividade-sigfox-plug-play/
* https://www.st.com/en/microcontrollers-microprocessors/stm32wl-series.html#overview
* IFPR: [Estudos sobre IoT](http://wiki.foz.ifpr.edu.br/wiki/index.php/Estudos_sobre_IoT)
* [KiCad EDA](https://www.kicad.org/)


***
## 7.6. TOOLS TO CRAFT PACKETS

- Series of [tools to craft, parse, send, analyze and crack](https://github.com/IOActive/laf) a set of LoRaWAN packets 
- [Cuidados de Segurança](https://arxiv.org/pdf/1712.02141.pdf): estudo interessante.
- Análise dos [pacotes](http://www.diva-portal.org/smash/get/diva2:1269488/FULLTEXT01.pdf), sob o aspecto de segurança.
- Artigo acadêmico interessante, repleto de referências: [Security Issues of Low Power Wide Area Networks in the Context of LoRa Networks](https://arxiv.org/pdf/2006.16554.pdf)
- [Possible Attacks on LoRaWAN Devices](https://www.trendmicro.com/en_us/research/21/a/Low-Powered-but-High-Risk-Evaluating-Possible-Attacks-on-LoRaWAN-Devices.html)
- [Millions of Devices Using LoRaWAN Exposed to Hacker Attacks](https://www.securityweek.com/millions-devices-using-lorawan-exposed-hacker-attacks)
- [Livro: Orchestrating and Automating Security for the Internet of Things: Delivering Advanced Security Capabilities from Edge to Cloud for Iot](https://www.amazon.com.br/Orchestrating-Automating-Security-Internet-Things/dp/1587145030)
- [Livro: Practical Iot Hacking: The Definitive Guide to Attacking the Internet of Things](https://www.amazon.com.br/Practical-IoT-Hacking-Fotios-Chantzis/dp/1718500904/ref=sr_1_2?__mk_pt_BR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=iot+security&qid=1635934651&s=books&sr=1-2&ufe=app_do%3Aamzn1.fos.25548f35-0de7-44b3-b28e-0f56f3f96147)
- Artigo interessante sobre [LoRaWAN Security](https://journals.riverpublishers.com/index.php/JICTS/article/download/7021/5607/24173) de Olivier Seller.
- [Paper](https://act-on.ioactive.com/acton/attachment/34793/f-87b45f5f-f181-44fc-82a8-8e53c501dc4e/1/-/-/-/-/LoRaWAN%20Networks%20Susceptible%20to%20Hacking.pdf) presenting attacks
- [Full Technical Brief](https://documents.trendmicro.com/assets/pdf/The%20Current%20State%20of%20LoRaWAN%20Security.pdf)

***
## 7.7. Cibernética, _big data_ e 5G
"Primas e sobrinhos de primeiro-grau" de IoT.
- [IMPORTANTE: estudar sobre integração](https://sol.sbc.org.br/livros/index.php/sbc/catalog/download/50/230/467-1?inline=1)

***
## 7.8. Regulamentações
* Homologação ANATEL - Eqp sem fio: https://youtu.be/qzFYl9QYlB0
* ANATEL:  https://www.youtube.com/watch?v=BIe0X3JyR70
* [ANATEL: Plano de uso espectro radiofrequencia 2021-2028](https://sei.anatel.gov.br/sei/modulos/pesquisa/md_pesq_documento_consulta_externa.php?eEP-wqk1skrd8hSlk5Z3rN4EVg9uLJqrLYJw_9INcO6BuHjoiKJHd4hNrhRe9QEyUEXyyFO8Qt7I1HZd7kBOXrBIJUsWe4VPVHk5Lp-8aeG4kZytozvyBtiL1NRoXeck)
* Testes-Certificação-Homologação de produtos: https://www.youtube.com/watch?v=tmBrvsw7M1s

***
## 7.9. [“Relatório do plano de ação – Iniciativas e Projetos Mobilizadores”](https://www.bndes.gov.br/wps/wcm/connect/site/269bc780-8cdb-4b9b-a297-53955103d4c5/relatorio-final-plano-de-acao-produto-8-alterado.pdf?MOD=AJPERES&CVID=m0jDUok) 

BOA LEITURA sobre IoT, sob um viés mais político-econômico!

É um dos produtos do estudo "Internet das Coisas: um plano de ação para o Brasil", liderado pelo Banco Nacional de Desenvolvimento Econômico e Social (BNDES), em parceria com o Ministério da Ciência, Tecnologia, Inovações e Comunicações (MCTIC). O estudo, que tem por objetivo propor um plano de ação estratégico para o país em Internet das Coisas (em inglês, Internet of Things - IoT), está dividido em quatro grandes fases:
* Diagnóstico Geral e Aspiração para o Brasil: obtenção de visão geral do impacto de IoT no Brasil, entendimento das competências de TIC do País e definição de aspirações iniciais para IoT no Brasil;
* Seleção de verticais e horizontais: definição de critérios-chave para seleção e priorização de verticais e horizontais;
* Aprofundamento e elaboração de plano de ação (2018 -2022): aprofundamento nas verticais priorizadas, elaboração de visão para IoT para cada vertical e elaboração de Plano de Ação 2018-22;
* Suporte à implementação: apoio à execução do Plano de Ação 2018-22. As três primeiras fases são compostas de nove produtos principais. 

[DECRETO Nº 9.854, DE 25 DE JUNHO DE 2019](http://www.planalto.gov.br/ccivil_03/_ato2019-2022/2019/decreto/D9854.htm)

[Ler também](http://www.abinee.org.br/informac/arquivos/aiot.pdf)

[Também: “Caminho para as Smart Cities - da Gestão Tradicional para a Cidade Inteligente"](https://pdfs.semanticscholar.org/73ad/60c15e31d845e8028aa7f342fc57408742b1.pdf?_ga=2.157434554.1829770298.1600726820-623471922.1594947165) 

***
## 7.10. Simuladores

Tenho minhas reservas ao abordar o assunto simuladores por conta das abissais aproximações e generalizações necessárias para representar minimamente a realidade. Pois estão, destacando claramente tratar-se de aproximações (modelagem), seguem alguns apontamentos interessantes:

- https://github.com/kartben/lorawan-node-simulator
- [FLoRa - Framework for LoRa](https://flora.aalto.fi/) is a simulation framework for carrying out end-to-end simulations for LoRa networks. It is based on the OMNeT++ network simulator and uses components from the INET framework as well.
- [CupCarbon IoT Simulator](http://cupcarbon.com/)
- TCC da Universidade Federal de Santa Catarina - [Victor Cesconetto de Piere](https://wiki.sj.ifsc.edu.br/images/9/9d/TCC_71_VICTOR_CESCONETTO_DE_PIERI.pdf)

***
## 7.11. Outros servidores

Servidores LoRaWAN privados: 
(i) [ChirpStack](https://www.chirpstack.io/project/guides/docker-compose/); 
(ii) [gotthardp](https://github.com/gotthardp/lorawan-server)

***
## 7.12. Satélites

É uma etapa mais audaciosa, mas voltar a vista para os astros costuma alavancar rápido as questões de cobertura. Por enquanto, tenho dúvida até mesmo sobre a banda de frequência satelital: C ou Ku?
- [Lacuna](https://lacuna.space/)
- [Swarm](https://swarm.space/)
- [Mareste](https://www.mareste.com.br/)
- [SES](https://www.ses.com/)
- [Hispamar](https://www.hispamar.com.br/solucoes-e-servicos/dados/iot)
- [tiny GS](https://tinygs.com/): [video](https://www.youtube.com/watch?v=ltJQjqm5bKA)
- [Neo Things IoT](https://www.neothingsiot.com/pt-br/)
- https://olhardigital.com.br/ciencia-e-espaco/noticia/saiba-tudo-sobre-o-projeto-starlink/101788

***

**ABANDONADO**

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
