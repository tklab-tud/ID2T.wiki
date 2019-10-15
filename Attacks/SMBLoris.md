In addition to the parameters from [BaseAttack](./BaseAttack) the _SMBLorisAttack_ currently supports the following attack parameters:

| Field name          | Type                    | Description                                                                    |
|---------------------|-------------------------|--------------------------------------------------------------------------------|
| attack.duration     | IntegerPositive         | Duration of the attack in seconds                                              |
| attackers.count     | IntegerPositive         | Number of attackers                                                            |
| ip.dst              | IPAddress               | IP address of the victim                                                       |
| ip.src              | IPAddress               | IP address of the attacker                                                     |
| mac.dst             | MACAddress              | MAC address of the victim                                                      |
| mac.src             | MACAddress              | MAC address of the attacker                                                    |
| packets.per-second  | Float                   | Number of packets sent per second by the attacker                              |

