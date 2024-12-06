
***
# 1. INTRODUÇÃO

>(i) Se há uma coisa pela qual a busca se mostra infindável é por **otimização**. E, geralmente, o que motiva as **pessoas** a tal melhoria continuada é o desejo de tornar os **processos** que os cercam o mais produtivo possível, ou seja, responsivos conforme a demanda (eficiente e resiliente) e ajustável (de modo ágil).

>(ii) Um aliado do qual dispomos atualmente é a tecnologia (domínio de um **conhecimento** específico), muitas das vezes, equivocadamente, confundida com inovação. Inovação está além, trata-se de colocar em prática a tecnologia para fundir duas perspectivas: (a) favorecer a vida das **pessoas**; e (b) promover a melhoria continuada (**processos ou sistemas**).

>(iii) Conheço das andanças pela Internet o professor [José Carlos de Souza Junior](https://youtu.be/LTUeHRKsBPA) do Instituto Mauá de Tecnologia, o qual sugere que para analisar o futuro de um negócio, levemos em consideração o tripé de inovação: _feasibility_ (factibilidade técnica – existe **tecnologia** para suplantar o desafio); _viability_ (viabilidade financeira – trata-se de um **processo** próspero e autossustentável); e _desirability_ (desejabilidade – atende aos interesses e anseios das **pessoas**).

Nestas três frases distintas quanto ao contexto, percebe-se as mesmas palavras chaves, de modo a destacar a **tríade elementar da plataforma laboral da sociedade** (acabei de inventar: 🤦‍♂️). 

![Figura_1_1](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_01/Figuras/Figura_1_1.jpg) Figura_1_1 Pessoas, processos e tecnologia|Pois então, sempre atentando quanto a estas três poderosas engrenagens motrizes **(pessoas, processos e tecnologia)**, foram estabelecidas as motivações para propulsão deste trabalho.
---|:---

***
## 1.1. OBJETIVOS

Em linhas gerais será abordado o tema LoRa&LoRaWAN, tendo por objetivo cobrir os seguintes **tópicos principais**:
1. explorar e integrar as partes componentes (sensores, atuadores, microcontroladores e transceptores) dos dispositivos IoT (_end-devices_);
2. compreender e implementar a conectividade em rede LPWAN, tratando especificamente dos _gateways_ e dos servidores de rede (_network server_); e
3. realizar o monitoramento (supervisório) e análise dos dados e informações coletadas (_application server_) visando a automação.

Para atingir os referidos objetivos, o **Capítulo_02** tratará dos conceitos teóricos básicos para compreensão dos parâmetros de configuração para efetivar as transmissões das mensagens via rádio frequência. Nos capítulos subsequentes, explora-se cada componente da solução, iniciando-se pelos dispositivos (_end-devices, motes ou nodes_) e seus sensores/atuadores agregados no **Capítulo_03**. No **Capítulo_04** será tratado dos _gateways_ ou concentradores que funcionam como pontes (_bridges_) entre meios distintos: (i) **_borda_** - os dispositivos IoT via rádio; e (ii) **_rede_** - servidor de rede que pode ser interligado via celular, Wi-Fi ou ethernet. No **Capítulo_05** será focado o Servidor de Rede LoRaWAN (LNS) que se encarrega das tarefas mais diversificadas e complexas da estrutura (cerne do sistema). O **Capítulo_06** foca no servidor de aplicação que realiza a integração com plataformas de visualização dos dados-informações captados. Já no derradeiro **Capítulo_07** será apresentada uma coletânea de ideias promissoras e prospecções que estão em ebulição no mercado de IoT.  

A cada capítulo, a exceção deste, **serão realizadas práticas voltadas a consolidar (tomar forma e sentido) o conteúdo teórico abordado**. Para tanto, serão elencados casos de uso prático (_hardware_, _firmware_, _gateway_, servidor ou plataforma) que **se tenha facilmente disponível (filosofia open source)**; não significando ser, talvez longe disto, a melhor solução. O importante é que servirá para desenvolver as habilidades básicas necessárias para estimular e aprofundar, futuramente, novas experimentações. 

Bem, preciso elencar quais serão os nossos **superaliados**: 
- **Dispositivos**: Heltec [Esp32](https://heltec.org/project/wifi-lora-32/)(V2)-WiFi-LoRa; End-Device [RD49C](https://www.radioenge.com.br/solucoes/iot/17-modulo-lorawan.html); [IoT DevKit - LoRaWAN](https://www.robocore.net/lorawan/iot-devkit-lorawan) 
- **Gateways**: RadioEnge ([Raspberry Pi](https://www.raspberrypi.org/) + [RD43HATGPS](https://www.radioenge.com.br/solucoes/iot/18-gateway-lorawan.html)); Laird Sentrius [RG191](https://www.lairdconnect.com/wireless-modules/lorawan-solutions/sentrius-rg1xx-lorawan-gateway-wi-fi-ethernet-optional-lte-us-only)
- **Redes**:  The Things Network - [TTN](https://www.thethingsnetwork.org/) (migrada para [TTS](https://www.thethingsindustries.com/docs/)); [ChirpStack](https://www.chirpstack.io/) (antes denominava-se LoRa Server)
- **Protocolos**: http, [MQTT](https://pt.wikipedia.org/wiki/MQTT); Segurança (Authentication LTS: [LNS e/ou CUPS](https://lora-developers.semtech.com/documentation/tech-papers-and-guides/how-to-use-lora-basics-station))
- **Plataformas**: [LORIoT](https://www.loriot.io/); [PROIoT](https://proiot.com.br/plataforma/); [TagoIO](https://tago.io/); [Eclipse_IoT](https://iot.eclipse.org/); [ThingsBoard](https://thingsboard.io/); [Node-RED](https://nodered.org/)🤔; [ScadaBR](http://www.scadabr.com.br/) (não está no melhor momento ... 😞)
- **Ferramentas**: [IDE Arduino](https://www.arduino.cc/), [GitHub](https://docs.github.com/pt), [SwaggerHub](https://app.swaggerhub.com/search): (dica API Rest - curso do [Julio de Lima](https://www.youtube.com/playlist?list=PLf8x7B3nFTl17WeEVj405tHlstiq1kNBX)) ... 🎖️ 🎖️ 🎖️ 🎖️ 🎖️ 

***
## 1.2. DEFINIÇÕES BÁSICAS
As siglas IoT e LPWAN constam nos objetivos desta apostila e torna-se fundamental defini-las neste ponto de partida.  

***
### 1.2.1. O que é IoT?
A **Internet das Coisas** (em inglês, _Internet of Things_ – IoT) é o conceito de conectar qualquer dispositivo à Internet e, mesmo que seja indiretamente, integrar dispositivos entre si (_device-to-device_ - D2D ou _Machine-to-machine_ - M2M). Uma “Coisa” (_thing_) é qualquer objeto com eletrônica incorporada que possa **transferir dados** por uma rede, **sem a necessidade da interação humana**. 

Interessante destacar a fundamental diferença entre “Internet” e a “Internet das Coisas”, registrando que IoT se caracteriza por seus “recursos limitados em todas as coisas”. Ou seja, **os dispositivos que integram a IoT costumam apresentar**: pouca memória, menor poder de processamento, menor largura de banda, menor taxa de transferência, pouco tamanho, baixo preço (para escalonar) e, principalmente, menor disponibilidade de energia. É claro, isto implica em quebra de paradigmas e adaptações (6LoWPAN e RoLL) para fazer a "Coisa" funcionar.

Há uma definição de **Internet das Coisas** a qual eu estimo:
> uma rede que conecta unicamente e exclusivamente “Coisas” a Internet. As “Coisas” possuem sensores/atuadores e uma potencial capacidade de programação. Através da exploração de identificação única e detecção, informações sobre a “Coisa” podem ser coletadas e o estado da “Coisa” pode ser alterado de qualquer lugar, a qualquer momento, por qualquer um (MINERVA; BIRU; ROTONDI, 2015).

Agora, sob o aspecto da prospecção de número de dispositivos, IoT não se mostra nada acanhada. Surgiram estimativas de se ter em 2020 (acho muito cedo: 🤦‍♂️) cerca de 50 bilhões de dispositivos IoT conectados no mundo. Portanto, num comparativo aproximado com a população mundial, a proporcionalidade será de seis a sete dispositivos por pessoa. Se vingar, **imaginem o potencial de negócios**. Pense bem: qualquer peça, máquina ou dispositivo que puder ter um processador embarcado, melhorando seu desempenho ou adicionando-lhe praticidade e funcionalidades, pode se tornar um dispositivo conectado. Por favor, me ajuda aqui, vamos contar juntos: (i) celular, _tablet_ ou "computador" (Raspberry Pi); (ii) _smartTV_; (iii) câmera de vigilância; (iv) ...; (v) ...; e (vi) ....

Vou aproveitar estas contas, para abrir um breve parêntese. Pegaram este número cabalístico de dispositivos e multiplicaram por um valor médio de consumo, chegando-se a conclusão que pode dar ruim. Em face ao resultado obtido, IoT surge atrelada a necessidade precípua de se otimizar a questão de consumo de energia, se não a conta energética será um impeditivo.

Essa vastidão de dispositivos destina-se a uma variedade de propósitos e visa atender à diversificados requisitos. Assim sendo, em redes para IoT, **não adianta generalizar, cada caso é um caso** e demanda uma análise específica para se chegar à solução otimizada. Uma resposta é sempre certeira ao tratar de IoT: **tudo depende dos requisitos ("razão de ser ou propósito")!** Quais são os requisitos a serem atendidos para resolver o seu problema?  Não vale ser como a querida e inocente Alice... saiba para aonde você quer chegar!?

Dentro de cada nicho que constitui a heterogeneidade do mundo IoT, escolhe-se a **tecnologia de conectividade mais apropriada à aplicação** em apreço. Comece pelos **requisitos macros** a serem considerados nesta intrigada escolha: 
- [x] área de cobertura geográfica; 
- [x] fornecimento-consumo de energia;
- [ ] demanda de operação: (i) medições de sensores [uplink]; ou (ii) atuadores e confirmações [downlink];
- [ ] taxa de transmissão (_throughput_), intrinsecamente associada à largura de banda; 
- [ ] latência e volume de dados a trafegar;
- [ ] meio de transmissão da conexão (cabeada, fibra-ótica, ondas eletromagnéticas ou outras);
- [ ] topologia da rede, mobilidade e quantidade-custo-benefício dos dispositivos;
- [ ] local de processamento principal (_cloud, fog, edge_ ou híbrido); 
- [ ] legado, interoperabilidade e integrabilidade (padronização);
- [ ] plataforma pública (contratada) ou privada (aberta ou fechada); e
- [ ] nível de confiabilidade, proteção e robustez.

Assim sendo, segue uma tabela comparativa de algumas das tecnologias mais conhecidas, destacando em especial: protocolo, alcance, frequência, taxa, IPv6 e topologia. 

Protocolo|Alcance|Frequência (Lg Band RX)|Taxa TX (Modulação)|IPv6|Topologia
---|---|---|---|---|---
Ethernet|100-2000 m|N/A|10 Gbps|Sim|Variada
Wi-Fi|50 m|2,4 / 5 GHz|1300 Mbps|Sim|Estrela
BLE|80 m|2,4 GHz|1 Mbps| Sim*|Estrela/Mesh
ZigBee|100 m|915 MHz / 2,4 GHz| 250 kbps|Sim|Estrela/Mesh
3G/4G|35-200 km|1900 / 2100 / 2500 MHz|1 / 10 Mbps|Sim|Estrela
NB-IoT|~20 km|<3G/4G> (200 kHz)|20 kbps (OFDMA)|-|-
SigFox|10-50 km|868 / 902 MHz (100 Hz)|10-1000 bps (UNB/GFSK/BPSK)| - | -
**LoRaWAN**| **2-5 Km**|**Sub-GHz** (50-125 kHz)|**0,3-50 kbps** (Chirp SS)|**?Sim?**|**Estrela**

Tabela_1_1 Comparativo de tecnologias [(Fonte: Departamento de Ciência e Tecnologia - UFMG)](https://homepages.dcc.ufmg.br/~mmvieira/cc/papers/internet-das-coisas.pdf)

No pau da goiaba (🤦‍♂️), **a função do IoT é coletar, transduzir e transportar os dados relevantes das "Coisas"** de forma a serem integrados ao mundo digital. Para tanto, faz-se necessário que os dados: (i) disponham de um propósito específico; e (ii) desemboquem na Internet, seja lá qual for o método de transmissão. Quando os end-devices não dispõem de IP (LoRaWAN é um protocolo do tipo não-IP), os gateways se encarregam de intermediá-los, ou seja, realizam a ponte entre a Internet e o dispositivo, por meio de comunicação sem fio (wireless).


***
### 1.2.2. O que é LPWAN?

**LPWAN é a abreviação de _Low Power Wide Area Network_** (em tradução livre, rede de grande alcance com baixo consumo de energia) e se refere as comunicações sem fio projetadas para enviar pacotes curtos de dados à longa distância e demandando o mínimo possível de energia (consumo da bateria baixo).

A figura a seguir apresenta o agrupamento de algumas das soluções sem fio disponíveis; considerando-se, tão somente, o quesito área de cobertura da rede (próximo, WPAN, WLAN, WNAN ou WWAN).
 
![Figura_1_2](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_01/Figuras/Figura_1_2.jpg) 

Figura_1_2 Área de cobertura de soluções sem fio [(Fonte: LPWAN Technologies for IoT and M2M Applications)](https://books.google.com.br/books?id=68i2DwAAQBAJ&printsec=frontcover&hl=pt-BR&source=gbs_ge_summary_r&cad=0#v=onepage&q&f=false) 

Há enorme gama de tecnologias candidatas para proverem soluções em LPWAN, conforme apresentado em destaque na Figura_1_2. **A rede LPWA trata-se de uma ramificação das tecnologias IoT**; portanto, IoT abrange um espectro maior (grande “guarda-chuva”) englobando todas as soluções de conectividade das coisas, sejam sem fio ou cabeada.

No presente trabalho, a intenção é focar no que diz respeito à LPWAN; mais especificamente, na combinação de modulação-protocolo-tecnologia denominada **LoRa and LoRaWAN**, sublinhado na Figura_1_2. 

***
## 1.3. BREVÍSSIMO HISTÓRICO

Uma abordagem usual seria escrever detalhadamente sobre a revolução industrial e suas evoluções, já que **IoT é uma criação que germinou das transformações industriais**. Vou explicar melhor, a Indústria 4.0 e/ou IIoT (há firulas que os diferenciam), Industrial Internet of Things (Internet Industrial das Coisas) fomentam toda a ideia que impulsiona o IoT, porém **atendem público-alvo e requisitos diferentes**. Enquanto o IoT é direcionado para o mercado consumidor como casas inteligentes, conectividade pessoal (exemplificando, monitores cardíacos) e prover comodidades; o IIoT assume uma maior abrangência e fidelidade de dados para aplicações mais profissionais, tais como: energia, fabril, agricultura, equipamentos médicos, varejo, transporte, logística, aviação e outras.

Por exemplo, a telemetria na Fórmula 1, faz tempo é algo bem interessante e explorado. Mas se pararmos para pensar o desenvolvimento no campo da aviação, vamos nos deparar com um Centro de Controle de Manutenção em solo; monitorando em tempo real e, em alguns casos, solucionando remotamente e "assustadoramente" a saúde de uma turbina, dessas "Coisas" aladas sobre nossas cabeças. Trazendo mais para o alcance do solo, temos o monitoramento de frotas ou o rastreamento do seu veículo ou o gerenciamento da temperatura do container refrigerado passando na sua rua. 

A corrida tecnológica é páreo-a-páreo, onde um segmento puxa o outro. Assim sendo, uma síntese das **fases da indústria** nos apresenta um valioso histórico evolutivo, que também se presta para entender IoT: 
- 1.0: o despertar das máquinas (engenho, vapor e mecanização); 
- 2.0: frenesi da produção e progressos científicos, em especial nos campos da eletricidade, transporte, medicina e química (destaque para aço e o petróleo); 
- 3.0: miniaturização da eletrônica e “saltos quânticos” das áreas de automação e tecnologia da informação e comunicações; e 
- 4.0: atualmente, só se fala nisto: **Indústria 4.0** (🏭). Veja bem, a era do conhecimento trancafiado a sete chaves ficou para trás e adentramos na **era do conhecimento compartilhado, modelo distribuído e das inovações exponenciais**, sendo mera perda de tempo ficar esperneando. Guarde uma nova carta na manga: **customização de processos por meio das iterações entre máquinas**. A "carta" de automação deveria estar gasta de tanto uso; o que, infelizmente, não é o  caso em muitos segmentos. 
![Figura_1_3](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_01/Figuras/Figura_1_3.jpg)  Figura_1_3 Evolução da Indústria

É evidente que não há uma delimitação perfeita definindo o momento de transição entre as fases evolutivas. Mas posso dizer, com algum receio de errar (🤦‍♂️), que adentramos na fase atual quando passamos a **valorar mais o poder da integração e da virtualização**. O que quero dizer?

Já está bem desgastada esta exemplificação; no entanto, evidencia de forma incontestável a integração no dia-a-dia. Na palma de nossas mãos, dispomos de vários recursos numa coisa só: uma máquina fotográfica, um navegador GPS, uma calculadora, um portal pra Internet, uma biblioteca digital, uma plêiade de documentos (Carteira de Trabalho, e-Título, CPF, passaporte de vacina, CNH e RG), um gravador de áudio, um mundo de aplicativos (dentre os quais, sua agência bancária) e, impressionantemente, um telefone celular que até fala. Os aplicativos mobile já são descendentes d**a mãe mundial da integração que é a Internet**, a qual não satisfeita está adotando e abraçando (conectando) todas as "Coisas". A título de bônus, uma sondagem: quanto você está ligado(a) em integrar "Coisas", já ouviu falar em [IFTTT](https://ifttt.com/) ou [Zapier](https://zapier.com/)? São integradores de aplicativos!

A **virtualização** se apresenta de uma maneira mais sutil, talvez a sombra de uma transformação mais complexa, hiperconectada e competitiva que fora chamada de globalização. Sob o viés tecnológico da globalização, observamos o estilo de vida e visão de mundo sendo transformados: pelas redes sociais, plataformas de _crowdsourcing_ (comunidades de colaboração), pelos ecossistemas de negócios, pelas fintechs e financiamentos colaborativos (_crowdfunding_), pelo e-commerce, pelo ensino à distância, computação em nuvem, pelos portais de passeios virtuais ([museus](https://www.melhoresdestinos.com.br/museus-virtuais.html) e [_Google Earth_](https://www.youtube.com/watch?v=K5i6tjtVDkA)), pelos jogos de realidade aumentada e simuladores, pelo trabalho remoto (videoconferência, _home-office_ e telemedicina) e por aí vai. Extrapolando as ideias, essa transformação global não poupou sequer o campo de batalha, que o diga o 11 de setembro de 2001 e, para jogar a pá de cal, a fatídica pandemia. Se liga gafanhoto ou se atira na [Ilha Bouvet](https://www.google.com/maps/place/Ilha+Bouvet/@-54.8627427,-0.1378917,587603m/data=!3m1!1e3!4m5!3m4!1s0xb78334e1953bbe3f:0xb6a0b8d710feb84b!8m2!3d-54.423199!4d3.413194): :earth_americas:. 

Literalmente, **o mundo encolheu e fundiu o real e o virtual** e essa fusão, a qual chamo simploriamente de simbiose (integração) e virtualização (uma das perspectivas da globalização), começou a ficar cada vez mais consolidada na virada do século, promovendo as transformações exponenciais a olhos vistos e arregalados: 👀. Pensei em comentar sobre [IA](https://www.gpstesouro.com/inteligencia-artificial-nua-e-crua/), porém vou me valer o direito de ficar de boca fechada. 

***
## 1.4. MOTIVAÇÃO PARA O ESTUDO

A introdução do capítulo foi um aperitivo e preparativo para este tópico final. A solução IoT, independente da escolha, deve ser contemplada sob três aspectos: **pessoas, processos e tecnologia**.

Primeiro **capital humano (pessoas)**, pode parecer desconcertante: IoT não é coisa de amadores, porém de profissionais com inspiração, vocação e transpiração tecnológica; onde, ouso dizer (🤦‍♂️), se inserem perfeitamente alguns _pur-sang_ de movimentos [_makers_](https://youtu.be/UoBUXOOdLXY) (sou fã da nobreza de propósito destes entusiastas), apesar do necessário crivo dentre invenção e inovação. Há uma demanda enorme por profissionais capacitados e competentes para enxergar o ecossistema IoT como um todo (sistematicamente, do sensor ao _dashboard_) e "algumas++" empresas estão ainda amadurecendo para prestarem um suporte técnico adequado (o mercado se ressente neste quesito - SUPORTE TÉCNICO; simplesmente, joga-se o produto nas mãos dos usuários e se virem ... é sério!). Há notoriamente um degrau cultural a ser vencido! Outra questão a considerar, as pessoas são magníficas em **criatividade, originalidade e inovação**; porém, na medida do possível, devem ser aliviadas das tarefas pesadas, rotineiras e enfadonhas em favor da automação. Sendo provocador, foi-se o tempo de descarregar uma carga de tijolos como faziam nossos ancestrais "pré-indústria": 🤔. Na verdade, na verdade, faça sua reflexão: **melhoria de processos é lapidar o passado; já produtos (serviços ou soluções integradas) inovadores é predizer o futuro**. 

![Figura_1_4](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_01/Figuras/Figura_1_4.jpg) 
Figura_1_4 Tempos idos

Recordando: **tudo depende** de uma boa análise, diagnóstico claro e customização dos requisitos e, graças ao largo espectro de tecnologias disponíveis, é possível atingir com assertividade a "dor do cliente"; repito mais uma ou quantas vezes for necessário, **desde que se entenda, perfeitamente, os seus requisitos pétreos**. Neste ponto mora o cerne da questão, os requisitos adequados somente serão levantados caso os **processos/métodos** críticos tenham sofrido a **transformação e ruptura digital**. É difícil acreditar que definir as metas de inovação e os indicadores de performance (medições - KPIs - dados e informações mais relevantes) costumam ser os maiores desafios, de modo que IoT produza resultados efetivos e agregue valor. Esta cultura orientada e ajustada ao cliente, infelizmente, entra em conflito com o mercado conservador que tem como foco escalar a produção de dispositivos e, meramente, vender conectividade; o que também faz parte do jogo. 

Pessoas, processos e, por último ... **tecnologia** é para ser utilizada, não dá pra se apegar que logo à frente tem outra (tecnologia): desapega, desapega e desapega! Bá, acabo de garantir um puxão de orelha (👂), mas nunca esqueço este sábio conselho: “think big, start small and scale fast”.

**Pega a regra de ouro que todo mundo sabe mas que é dureza por em prática:** 
- [x] **procurar uma galera à altura para a brincadeira** (seleção de talentos excepcionais e multidisciplinares); 
- [x] **fazer o dever de casa** [realizar as escolhas estratégicas: (i) pivotar o modelo de negócio, caso o cenário (tecnológico ou regulatório) ou desafios de mercado exijam; (ii) tornar os processos críticos otimizados; e/ou (iii) vislumbrar produtos/serviços/simbioses inovadoras]; e
- [x] **só depois, descer pro playground** (explorar e se lambuzar com as tecnologias, sejam incrementais e/ou disruptivas).

***
### E aí, cadê a motivação?

Bem, numa sucinta frase: **LoRa&LoRaWAN é um casal foda!** 
(não é mais dupla, ascenderam ao _status_ de casal e parece que tá em alta a expressão "foda" na literatura brasileira: 🤦‍♂️)

Primeiro as "damas": **LoRa é a tecnologia de transmissão** (técnica de modulação proprietária) mantida pela Semtech™. A LoRa oferece soluções para problemas reais em comunicação sem fio, destacando-se como principais características: **transmissões de longo alcance, baixo consumo de energia em sistemas de borda, comunicação segura de dados (sempre há controvérsias) e utiliza as frequências ISM** (_Industrial Scientific and Medical_), não licenciadas. Das bandas de frequências ISM, destacam-se em negrito as usualmente utilizadas para modulação LoRa no Brasil: 169 MHz, **433 MHz**, 868 MHz, **915 MHz**, 2.4 GHz e 5 GHz. Dentro da banda regional [AU**915**-928](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/raw/master/Ap%C3%AAndices/PlanoFreq_AU915x.pdf) MHz, há as sub-bandas (AU915.a, AU915.b, AU915.c, ...) e os, respectivas, 8 (oito) canais de frequências em cada sub-banda. 

O fator atrativo do "varão" **protocolo LoRaWAN** é o seu baixo custo em termos de estrutura de telecomunicações, tratando-se de um padrão aberto que define o sistema de comunicação LPWAN e opera acima da camada física-enlace LoRa. Há uma disseminação grande de hardware e plataformas públicas e privadas que adotam este padrão. É claro, nem tudo são flores, assimile o golpe: **BAIXO THROUGHPUT, o que representa mensagens curtas, espaçadas e sujeita à latência**. Só não vale dizer que eu não avisei.

Tá ... tá sem saco para ler todo o capítulo e veio direto aqui pro final. Muito bem, num curto resumo: citamos IoT, definimos LPWAN, apresentamos um breve histórico, apenas arranhamos a superfície LoRa&LoRaWAN e, mais importante,  **lá vai o sermão do engodo do conhecimento** (trecho extraído do [livro Faça Simples](https://www.amazon.com.br/Fa%C3%A7a-Simples-definitivo-transformar-descomplicada-ebook/dp/B082T4K1XK) de Gustavo Caetano). 
>"A ideia aqui é que só porque você pode medir alguma coisa, não significa que você deva. Os números só são úteis quando ajudam a fazer ajustes e tomar decisões melhores, caso contrário, eles distraem e consomem um tempo precioso que poderia estar sendo usado de maneira estratégica em atividades que vão fazer seu negócio mais próspero, seu produto melhor e os seus usuários mais felizes. Para isso, é preciso saber definir quais são suas métricas mais importantes".  

Caso tenha achado um pouco intensivas as deixas para provocar seu pensamento crítico neste capítulo, achou certo! Não se deixe levar pelo "canto da sereia" e mantenha o foco no SEU propósito. Antes de enveredar por um tecnologia, pense e repense: **qual é o SEU negócio ou projeto?** Como a solução tecnológica (seja qual for) **pode alavancar o SEU negócio?** Se depois de fazer enfumaçar o cerebelo a **SUA solução** apontar para IoT -> LPWAN -> LoRa&LoRaWAN ... VAMOS ADIANTE!

Findo registrando que foi muito prazeroso escrever esta introdução, um pouco, por conta da informalidade, irreverência e liberdade do homenzinho dos pitacos; que fecha os olhos e manda ver, sendo apropriado para quem prefere ouvir uma triste verdade do que uma alegre mentira [(relaxe - 🤦‍♂️)](https://www.youtube.com/watch?v=HRS8N7wpcG0). Depois de tanto me emprestar seus sentidos (olhos e ouvidos), nos próximos capítulos, prepare-se para fazer calos nas mãos: 🤲.   

> 👍 **Agora sim**, aprofunde os conhecimentos percorrendo os links do capítulo. [Mas, não esqueça de voltar ...](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/wiki/Cap%C3%ADtulo_02---Conceitos-B%C3%A1sicos)
 
![Figura_1_5](https://github.com/Mario-Camara/IoT-LPWAN-LoRa-LoRaWAN/blob/master/Cap%C3%ADtulo_01/Figuras/Figura_1_5.jpg) 
Figura_1_5 Nuvem de palavras