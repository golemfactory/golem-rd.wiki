# IPFS

"The InterPlanetary File System (IPFS) is a new hypermedia distribution protocol, addressed by content and identities" [website](http://ipfs.io). In Golem IPFS may be used primarily as a data transfer protocol, for sending task input data and results. 

## Overview of task data transfer using IPFS:

1. Task requester creates the following data files for each subtask:
 * a script file `script.py` to be executed at the compute node's VM, 
 * a configuration `subtask.conf` file to be read by the script,
 * a data file `task.data` shared by all subtasks,
 * a data file `subtask.data` specific to the particular subtask.

2. Task requester adds data files for each subtask to its IPFS repository and pins them
(so that they will not get garbage-collected).

3. Taks requester creates a directory object for each subtask, with the links for 
each data file added in step 2 (`scipt`, `config`, `task-data`, `subtask-data`).

4. Task requester sends the hash (address) of the directory object to the compute node using
some Golem messaging protocol (not IPFS).

5. Compute nodes retrieve the task data from their IPFS repositories using the received hash.

6. After a subtask is computed, the compute node adds the result file to its IPFS repository, pinned,
and sends the hash of the result file back to the requester node.

7. The requester node collects all subtask results, unpins the directory object for the task, so that
the task data will be eventually deleted.

8. Optionally: the requester informs all compute nodes that they may unpin subtask results.


## IPFS implementation

IPFS client is implemented in Go (but Go is not required to use it). Linux and Windows binaries can be downloaded from https://gobuilder.me/github.com/ipfs/go-ipfs/cmd/ipfs. 

IPFS client runs as a daemon and can be controlled using a command-line interface or via a HTTP API exposed on port 5001 (default port number, configurable). 

Example command line for getting contents of an object identified by `QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe` (`base58` encoding of the object's multihash):
```
$ ipfs object get /ipfs/QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe
{
  "Links": [
    {
      "Name": "about",
      "Hash": "QmZTR5bcpQD7cFgTorqxZDYaew1Wqgfbd2ud9QqGPAkK2V",
      "Size": 1688
    },
    {
      "Name": "contact",
      "Hash": "QmYCvbfNbCwFR45HiNP45rwJgvatpiW38D961L5qAhUM5Y",
      "Size": 200
    },
    {
      "Name": "help",
      "Hash": "QmY5heUM5qgRubMDD1og9fhCPA6QdkMp3QCwd4s7gJsyE7",
      "Size": 322
    },
    {
      "Name": "quick-start",
      "Hash": "QmUzLxaXnM8RYCPEqLDX5foToi5aNZHqfYr285w2BKhkft",
      "Size": 1697
    },
    {
      "Name": "readme",
      "Hash": "QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
      "Size": 1102
    },
    {
      "Name": "security-notes",
      "Hash": "QmTumTjvcYCAvRRwQ8sDRxh8ezmrcr88YFU7iYNroGGTBZ",
      "Size": 1027
    }
  ],
  "Data": "\u0008\u0001"
}
```
The same command via HTTP API:
```
$ curl "http://127.0.0.1:5001/api/v0/object/get?arg=QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe&encoding=json"
{
  "Links": [
    {
      "Name": "about",
      "Hash": "QmZTR5bcpQD7cFgTorqxZDYaew1Wqgfbd2ud9QqGPAkK2V",
      "Size": 1688
    },
[...]
```

### Python API

There is a python module that uses the HTTP API: https://github.com/ipfs/python-ipfs-api
Example use:
```
>>> import ipfsApi
>>> api = ipfsApi.Client('127.0.0.1', 5001)
>>> obj = api.object_get('QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe')
>>> obj
{u'Data': u'\x08\x01', u'Links': [{u'Hash': u'QmZTR5bcpQD7cFgTorqxZDYaew1Wqgfbd2ud9QqGPAkK2V', u'Name': u'about', u'Size': 1688}, {u'Hash': u'QmYCvbfNbCwFR45HiNP45rwJgvatpiW38D961L5qAhUM5Y', u'Name': u'contact', u'Size': 200}, {u'Hash': u'QmY5heUM5qgRubMDD1og9fhCPA6QdkMp3QCwd4s7gJsyE7', u'Name': u'help', u'Size': 322}, {u'Hash': u'QmUzLxaXnM8RYCPEqLDX5foToi5aNZHqfYr285w2BKhkft', u'Name': u'quick-start', u'Size': 1697}, {u'Hash': u'QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB', u'Name': u'readme', u'Size': 1102}, {u'Hash': u'QmTumTjvcYCAvRRwQ8sDRxh8ezmrcr88YFU7iYNroGGTBZ', u'Name': u'security-notes', u'Size': 1027}]}
```

## IPFS Performance

In order to measure IPFS' file transfer robustness, following tests were performed:
  1. Single source, multiple leech file download with bandwidth limited by testing machine's hardware capabilities.
  2. Single source, multiple leech file download with constrained network link parameters.
  3. Single / multiple source, multiple leech file download in IMUNES simulated environment, with constrained network link parameters and in presence of NAT.

In case of 1. and 2., each IPFS BitSwap measurement was contrasted with the IPFS HTTP Gateway (GW) file download. 

Each IPFS node lived in a separate Docker container. The host machine's operating system was Ubuntu 14.04 LTS, network stack parameters set to default. 


Note that presented numbers serve for guidance purposes only.

1. Unlimited bandwidth

  | Nodes  | Method  | 1MB file      | 10MB file      | 100MB file       | 250MB file       |
  | :----- |:-------:| ------------- | -------------  | ---------------- | ---------------- |
  |        |         | `min, avg, max [ms]` | `min, avg, max [ms]` | `min, avg, max [ms]` | `min, avg, max [ms]` |
  | 1 + 1 | GW   | `14, 14, 14` | `54, 54, 54` | `319, 319, 319` | `722, 722, 722` |
  |        | IPFS | `63, 63, 63` | `298, 298, 298` | `2698, 2698, 2698` | `6458, 6458, 6458` |
  | 2 + 1 | GW   | `11, 11, 12` | `66, 71, 75` | `471, 490, 510` | `1262, 1274, 1287` |
  |        | IPFS | `96, 97, 98` | `416, 456, 496` | `4636, 4709, 4782` | `13916, 14083, 14250` |
  | 3 + 1 | GW   | `8, 12, 13` | `78, 89, 103` | `695, 709, 732` | `1775, 1793, 1804` |
  |        | IPFS | `133, 134, 135` | `845, 929, 988` | `8796, 9296, 9876` | `23089, 23836, 24382` |
  | 4 + 1 | GW   | `10, 12, 14` | `113, 128, 138` | `775, 819, 847` | `2255, 2478, 2796` |
  |        | IPFS | `174, 183, 193` | `966, 1239, 1374` | `11460, 13025, 14207` | `29495, 31976, 34364` |
  | 5 + 1 | GW   | `21, 26, 33` | `92, 126, 150` | `830, 911, 974` | `3736, 4416, 4789` |
  |        | IPFS | `209, 281, 323` | `1724, 1902, 2107` | `18224, 19629, 20500` | `42361, 45177, 46521` |
  | 6 + 1 | GW   | `17, 30, 40` | `146, 173, 194` | `1060, 1193, 1428` | `8001, 8559, 9415` |
  |        | IPFS | `236, 301, 344` | `2308, 2855, 3107` | `23118, 25904, 27797` | `59297, 61800, 65902` |
  | 7 + 1 | GW   | `12, 28, 44` | `123, 165, 189` | `1235, 1862, 2384` | `9219, 10056, 10970` |
  |        | IPFS | `346, 435, 506` | `3483, 4045, 4552` | `29789, 35642, 39193` | `75561, 84398, 93032` |
  | 8 + 1 | GW   | `46, 53, 56` | `113, 176, 206` | `1821, 2722, 3671` | `11285, 13762, 15231` |
  |        | IPFS | `395, 547, 710` | `3489, 4825, 5715` | `35876, 42671, 48325` | `93624, 110004, 121591` |
  | 9 + 1 | GW   | `17, 30, 39` | `100, 151, 204` | `2638, 3441, 4083` | `14029, 15258, 16280` |
  |        | IPFS | `478, 640, 774` | `5300, 6041, 7089` | `53789, 58589, 64898` | `126437, 140962, 156322` |
  | 10 + 1 | GW   | `11, 28, 42` | `138, 217, 258` | `3313, 4053, 4724` | `17238, 18047, 19015` |
  |        | IPFS | `515, 732, 963` | `7002, 7787, 8581` | `71069, 75899, 85368` | `167049, 181551, 199254` |


2. Constrained link parameters

  * 100Mbps maximum network bridge throughput
  * 25ms packet delay
  * 0.02% packet loss

  | Nodes  | Method  | 1MB file      | 10MB file      | 100MB file       | 250MB file       |
  | :----- |:-------:| ------------- | -------------  | ---------------- | ---------------- |
  |        |         | `min, avg, max [ms]` | `min, avg, max [ms]` | `min, avg, max [ms]` | `min, avg, max [ms]` |
  | 1 + 1 | GW   | `290, 290, 290` | `1729, 1729, 1729` | `24713, 24713, 24713` | `75702, 75702, 75702` |
  |        | IPFS | `341, 341, 341` | `5408, 5408, 5408` | `94995, 94995, 94995` | `105120, 105120, 105120` |
  | 2 + 1 | GW   | `414, 538, 662` | `1725, 1959, 2194` | `27243, 28070, 28896` | `74008, 77663, 81319` |
  |        | IPFS | `488, 505, 522` | `6563, 8511, 10460` | `97272, 98253, 99234` | `175426, 267797, 175426` |
  | 3 + 1 | GW   | `429, 471, 537` | `2166, 2950, 4337` | `31938, 34462, 37212` | `80330, 81109, 82231` |
  |        | IPFS | `441, 591, 687` | `8314, 8938, 9363` | `93266, 93287, 93304` | `229452, 230035, 230754` |
  | 4 + 1 | GW   | `390, 624, 864` | `2106, 3446, 4949` | `31160, 34959, 37837` | `89680, 92236, 96114` |
  |        | IPFS | `610, 849, 1169` | `7636, 8823, 9443` | `92223, 94787, 100479` | `228616, 230008, 230978` |
  | 5 + 1 | GW   | `325, 532, 907` | `3302, 4323, 6417` | `39408, 43372, 48197` | `76785, 103125, 113679` |
  |        | IPFS | `762, 838, 1030` | `9859, 10184, 10888` | `95898, 96576, 96978` | `236687, 237235, 237598` |
  | 6 + 1 | GW   | `357, 616, 1222` | `2939, 4646, 8277` | `34889, 48942, 56925` | `113495, 127074, 140382` |
  |        | IPFS | `458, 637, 724` | `8346, 9327, 9921` | `86139, 86633, 87109` | `204286, 204724, 205193` |
  | 7 + 1 | GW   | `487, 659, 1038` | `3243, 5169, 7833` | `48994, 58005, 67109` | `137386, 148591, 159214` |
  |        | IPFS | `478, 921, 1092` | `11302, 11495, 11826` | `91712, 92355, 92676` | `233317, 234013, 234404` |
  | 8 + 1 | GW   | `493, 680, 827` | `4776, 6255, 8090` | `57119, 65335, 72567` | `154492, 168597, 180317` |
  |        | IPFS | `584, 850, 943` | `10525, 11138, 11505` | `109672, 110071, 110835` | `256830, 259961, 262228` |
  | 9 + 1 | GW   | `570, 760, 863` | `5443, 7089, 9550` | `61010, 73061, 81876` | `172405, 189205, 198594` |
  |        | IPFS | `801, 1158, 1267` | `12043, 12774, 13451` | `129481, 131457, 135737` | `301425, 303063, 307721` |
  | 10 + 1 | GW   | `510, 833, 1115` | `4311, 7401, 9865` | `54530, 79620, 89412` | `200310, 212698, 220753` |
  |        | IPFS | `909, 1188, 1425` | `13058, 14102, 15446` | `151101, 155616, 163443` | `372693, 385740, 414315` |


3. IMUNES

## Reliability issues
https://github.com/imapp-pl/golem_rd/issues/80#issuecomment-321543083

## References

* IPFS paper: https://ipfs.io/ipfs/QmR7GSQM93Cx5eAg6a6yRzNde1FQv7uL6X1o4k7zrJa3LX/ipfs.draft3.pdf
* API Reference: https://ipfs.io/docs/api/
* Command Reference: https://ipfs.io/docs/commands/
