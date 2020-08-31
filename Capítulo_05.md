Capítulo_05

LoRaWAN Specification 1.0

LoRaWAN Specification 1.01

LoRaWAN Specification 1.02

[LoRaWAN Specification 1.03](https://lora-alliance.org/sites/default/files/2018-07/lorawan1.0.3.pdf)
The LoRaWAN 1.0x specification requires a single, shared, secret key, the Application Key (AppKey). The AppKey is used to derive two session keys: the AppSKey and the NwkSKey.

[LoRaWAN Specification 1.1](https://lora-alliance.org/sites/default/files/2018-04/lorawantm_specification_-v1.1.pdf)

[1.1 - Back-End Interfaces v1.0 - Roaming](https://lora-alliance.org/sites/default/files/2018-04/lorawantm-backend-interfaces-v1.0.pdf)
New in LoRaWAN 1.1 is the Network Key (NwkKey). This is a 128-bit key which is used to derive three session keys:
* FNwkSIntKey (Forwarding Network Session Integrity Key)
   * Used by an end device to calculate the MIC for all uplink messages
* SNwkSIntKey (Serving Network Session Encryption Key)
   * Used by an end device to verify the MIC for all downlink messages
* NwkSEncKey (Network Session Encryption Key)
   * Used for the encryption of MAC commands

The AppKey is still used to generate the AppSKey.