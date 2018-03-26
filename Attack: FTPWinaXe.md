The _FTPWinaXeExploit_ currently supports the following attack parameters:

| Field name          | Description                                                                    |
|---------------------|--------------------------------------------------------------------------------|
| custom.payload      | Payload string to be delivered by the attack                                   |
| custom.payload.file | Path of payload to be delivered by the attack                                  |
| inject.at-timestamp | Starts injecting the attack at the given unix timestamp                        |
| inject.after-pkt    | Starts injecting the attack after the given packet number                      |
| ip.src              | IP address of the attacker                                                     |
| ip.src.shuffle      | Randomizes the source IP address if ip.src is a list of ip addresses           |
| ip.dst              | IP address of the victim                                                       |
| mac.src             | MAC address of the attacker                                                    |
| mac.dst             | MAC address of the victim                                                      |
| packets.per-second  | Number of packets sent per second by the attacker                              |

