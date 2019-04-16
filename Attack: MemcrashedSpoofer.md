The _MemcrashedSpooferAttack_ currently supports the following attack parameters:

| Field name          | Description                                                                    |
|---------------------|--------------------------------------------------------------------------------|
| attack.duration     | Duration of the attack in seconds                                              |
| inject.after-pkt    | Starts injecting the attack after the given packet number                      |
| inject.at-timestamp | Starts injecting the attack at the given unix timestamp                        |
| ip.dst              | IP address of the intermediate bots                                            |
| ip.src              | IP address of the attacker                                                     |
| ip.victim           | IP address of the victim                                                       |
| mac.dst             | MAC address of the victim                                                      |
| mac.src             | MAC address of the attacker                                                    |
| packets.per-second  | Number of packets sent per second by the attacker                              |

