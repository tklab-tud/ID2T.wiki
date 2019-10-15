In addition to the parameters from [BaseAttack](./BaseAttack) the _SMBScanAttack_ currently supports the following attack parameters:

| Field name          | Type                    | Description                                                                    | Options |
|---------------------|-------------------------|--------------------------------------------------------------------------------|---------|
| hosting.ip          | IPAddress               | IP address(es) of hosting targets.                                             |
| hosting.version     | String                  | Protocol (SMB) version of hosts.                                               |
| ip.dst              | IPAddress               | IP address of the victim                                                       |
| ip.src              | IPAddress               | IP address of the attacker                                                     |
| ip.src.shuffle      | Boolean                 | Randomizes the source IP address if ip.src is a list of ip address             |
| mac.dst             | MACAddress              | MAC address of the victim                                                      |
| mac.src             | MACAddress              | MAC address of the attacker                                                    |
| packets.per-second  | Float                   | Number of packets sent per second by the attacker                              |
| port.src            | Port                    | Ports used by the attacker                                                     |
| port.src.shuffle    | Boolean                 | Randomizes the source ports if port.src is a list of ports                     |
| protocol.version    | String                  | Protocol (SMB) version of attacker.                                            |
| src.platform        | SpecificString          | OS of attcking system.                                                         | ["win7", "win10", "winxp", "win8.1", "macos", "linux", "win8", "winvista", "winnt", "win2000"] |
| target.count        | IntegerPositive         | Number of targets to attack; adds random targets if needed                     |

