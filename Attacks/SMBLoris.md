The _SMBLorisAttack_ currently supports the following attack parameters:

| Field name          | Description                                                                    |
|---------------------|--------------------------------------------------------------------------------|
| attack.duration     | Duration of the attack in seconds                                              |
| attackers.count     | Number of attackers                                                            |
| inject.after-pkt    | Starts injecting the attack after the given packet number                      |
| inject.at-timestamp | Starts injecting the attack at the given unix timestamp                        |
| ip.dst              | IP address of the attacker                                                     |
| ip.src              | IP address of the attacker                                                     |
| mac.dst             | MAC address of the victim                                                      |
| mac.src             | MAC address of the attacker                                                    |
| packets.per-second  | Number of packets sent per second by the attacker                              |

