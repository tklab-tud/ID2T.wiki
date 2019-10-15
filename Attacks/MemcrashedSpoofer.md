In addition to the parameters from [BaseAttack](./BaseAttack) the _MemcrashedSpooferAttack_ currently supports the following attack parameters:

| Field name          | Type                    | Description                                                                    |
|---------------------|-------------------------|--------------------------------------------------------------------------------|
| attack.duration     | IntegerPositive         | Duration of the attack in seconds                                              |
| ip.dst              | IPAddress               | IP address of the intermediate bots                                            |
| ip.src              | IPAddress               | IP address of the attacker                                                     |
| ip.victim           | IPAddress               | IP address of the victim                                                       |
| mac.dst             | MACAddress              | MAC address of the victim                                                      |
| mac.src             | MACAddress              | MAC address of the attacker                                                    |
| packets.per-second  | Float                   | Number of packets sent per second by the attacker                              |

