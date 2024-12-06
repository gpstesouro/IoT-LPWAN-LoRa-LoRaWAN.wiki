***
## 5. SERVIDOR DE REDE

> “Se seus **sonhos** estiverem **nas nuvens**, não se preocupe, pois eles estão no lugar certo; **agora construa os alicerces**.”

>"IoT e TIC talvez não precisem sofrer o dilema de quem veio primeiro, mas só avançam em frente se forem de mãos dadas".

Este capítulo será interessante e intenso pois aborda as "engrenagens motrizes" do sistema.

Dentro desta ideia, uma engrenagem se destaca: **protocolo MQTT**. Mas, apesar de muito versátil e poderoso ele é volátil com relação aos dados que trafegam, ou seja, os dados não tem histórico ou não persistem. É, eu sei, desenvolvedores não vão gostar desta minha colocação nua e crua; já que não é bem assim, por conta dos recursos retain, sessão (clean session), QoS, etc. Veja um curso [MQTT](https://www.youtube.com/watch?v=WqHIFSYMHy0&list=PLMmiQibT0iTblNNF_y6_xZfvid5LcWK6_) muito bacana do André Michelon no canal Internet e Coisas.

Mesmo assim, é interessante que se interligue o MQTT com um banco de dados, no nosso caso: MySQL. Quando se lida com BD, principalmente iniciantes (como eu), trata-se de uma tortura os privilégios e permissões de contas. Levei uma surra e registro aqui, para não esquecê-los, dois apontamentos que me auxiliaram bastante: (i) https://www.digitalocean.com/community/tutorials/como-criar-um-novo-usuario-e-conceder-permissoes-no-mysql-pt ; e  (ii) https://www.digitalocean.com/community/tutorial_series/how-to-troubleshoot-issues-in-mysql. 

Agora, sem querer desencaminhar ninguém, se o seu problema é passível de ser resolvido com Wi-Fi e você está a procura de uma plataforma legal, sugiro dar uma piscadela de olho no [Blynk](https://blynk.io/en/developers). Gostaria de dispor de uma plataforma LoRa&LoRaWAN tão amigável (simples), versátil e elegante.



Estudar pra ver do que se trata: https://m.media-amazon.com/images/G/01/sidewalk/privacy_security_whitepaper_final.pdf

Capítulo_05

* [LoRaWAN Specification 1.0](https://lora-alliance.org/sites/default/files/2018-05/2015_-_lorawan_specification_1r0_611_1.pdf)

* [LoRaWAN Specification 1.01](https://lora-alliance.org/sites/default/files/2018-05/lorawan1.0.1final_05apr2016_1099_1.pdf)

* [LoRaWAN Specification 1.02](https://lora-alliance.org/sites/default/files/2018-05/lorawan1_0_2-20161012_1398_1.pdf)

* [LoRaWAN Specification 1.03](https://lora-alliance.org/sites/default/files/2018-07/lorawan1.0.3.pdf)
The LoRaWAN 1.0x specification requires a single, shared, secret key, the Application Key (AppKey). The AppKey is used to derive two session keys: the AppSKey and the NwkSKey.

* [LoRaWAN Specification 1.1](https://lora-alliance.org/sites/default/files/2018-04/lorawantm_specification_-v1.1.pdf)

    * [Back-End Interfaces v1.0 - Roaming](https://lora-alliance.org/sites/default/files/2018-04/lorawantm-backend-interfaces-v1.0.pdf)

New in LoRaWAN 1.1 is the Network Key (NwkKey). This is a 128-bit key which is used to derive three session keys:

1. FNwkSIntKey (Forwarding Network Session Integrity Key)
   * Used by an end device to calculate the MIC for all uplink messages
2. SNwkSIntKey (Serving Network Session Encryption Key)
   * Used by an end device to verify the MIC for all downlink messages
3. NwkSEncKey (Network Session Encryption Key)
   * Used for the encryption of MAC commands

The AppKey is still used to generate the AppSKey.