The _DDoSAttack_ currently supports the following attack parameters:

| Field name          | Description                                                                    |
|---------------------|--------------------------------------------------------------------------------|
| attack.duration     | Duration of the attack in seconds                                              |
| attackers.count     | Number of attackers                                                            |
| inject.at-timestamp | Starts injecting the attack at the given unix timestamp                        |
| inject.after-pkt    | Starts injecting the attack after the given packet number                      |
| ip.src              | IP address of the attacker                                                     |
| ip.dst              | IP address of the attacker                                                     |
| mac.src             | MAC address of the attacker                                                    |
| mac.dst             | MAC address of the victim                                                      |
| port.src            | Ports used by the attacker                                                     |
| port.dst            | Ports to be scanned                                                            |
| packets.per-second  | Number of packets sent per second by the attacker                              |
| victim.buffer       | Number of replies the victim can send before breaking to the DDoS              |

