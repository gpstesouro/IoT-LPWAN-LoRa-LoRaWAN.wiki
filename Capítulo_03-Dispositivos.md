***
# 3. DISPOSITIVOS

> “Nunca tecnologia alguma vai substituir o ser humano, pois ele que a cria.” _RAMON_

Neste capítulo serão abordados os dispositivos (end-devices, motes ou nodes) e seus agregados (sensores e atuadores) e, também, na pilha de camadas do modelo OSI avançaremos mais um degrau. O canal oficial de consulta para embasar este capítulo não pode ser outro: [LoRa Alliance](https://lora-alliance.org/).

FIGURA_3_1 (adaptada)

Mas antes de iniciarmos preciso apresentar minha visão surrealista (🤦‍♂️). Diferentemente de alguns, não fico confortável ao fazer um paralelo da borda (_edge_) de conectividade LoRa&LoRaWAN com a rede de telefonia celular. Prefiro compará-la a um Wi-Fi "esquelético", consegue imaginar: (i) não transporta carga pesada (pequenino _throughput_); (ii) capaz de alçançar longas distâncias (verdadeiro "maratonista"); e (iii) consome pouquíssima energia (não é à toa que é raquítico). _I'm sorry_, cada um com sua licença poética e artística!  

Agora, sem querer desencaminhar ninguém, se o seu problema é passível de ser resolvido com Wi-Fi e você está a procura de uma plataforma legal, sugiro dar uma piscadela de olho no [Blynk](https://blynk.io/en/developers). Gostaria de dispor de uma plataforma LoRa&LoRaWAN tão amigável (simples), versátil e elegante.

***

## 3.1. PARÂMETROS LoRaWAN


 
```
FICAR ATENTO - RASCUNHO
These parameters are spreading factor, modulation bandwidth and error coding rate (Mais IMPORTANTES). Each one permitting a trade off between link budget, immunity to interference, spectral occupancy and nominal data rate.
Separar o que é parâmetro LoRA e parâmetro LoRaWAN (não confundir)
### Data Rate e Taxa de Dados Ajustável (_Adaptive Data Rate_, ADR)
### Ciclo de ocupação do canal (Duty Cicle): https://www.loratools.nl/#/airtime
### Identificadores e chaves (tipo de ativação OTAA e/ou ABP)
### Plano de Frequências
### Classes A, B e C (janelas de recepção) - Sincronismo (_uplink and downlink_)
### _Payload_ (vale pros dois) e confirmação de mensagem (não é uma prática recomendável, pois sobrecarrega o canal)
### CRC (_Cyclic Redundancy Check_ – Verificação Cíclica de Redundância) (vale pros dois)
```

***
## 3.2. VERTICIAIS (NICHOS) E SOLUÇÕES

https://www.gta.ufrj.br/ensino/eel878/redes1-2018-1/trabalhos-vf/lora/

***
## 3.3. SENSORES E ATUADORES

Sensores são a base de IoT e é através da capacidade em medir variáveis físicas que estes sistemas possibilitam agregar valor às mais diversas aplicações. A variedade de possibilidades de sensoriamento é imensa, ...


***
## 3.4. PRÁTICA 🤲 

Pode parecer estranho, mas a elaboração deste capítulo se iniciou pela prática e a razão de sê-lo foi a demanda por uma aplicação. Na verdade, encomendei um dispositivo (produto comercial) de telemetria (medição remota) de gás, cujas limitações me motivaram a tentar reproduzir uma solução caseira, tendo por base as características do produto. Farei o melhor, iniciando em 24 Set 2020 com plano de conclusão em 1 (uma) semana. Portanto, segura um pouco que em outubro, já volto com novidades! 🚧 
