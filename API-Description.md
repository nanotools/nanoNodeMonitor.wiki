# Overview

Nano Node Monitor comes with an API that can be accessed via HTTP at URL `http://<node-monitor-url>/api.php`, e.g. http://138.197.179.164/api.php 

The node monitor will respond with a JSON struct that looks as follows. All the information that is available at the node monitor's frontend (and more) is also delivered via the API. 

```
{  
   "nanoNodeAccount":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
   "nanoNodeAccountShort":"xrb_1f56s...89ehj",   
   "nanoNodeAccountUrl":"https:\/\/nano.meltingice.net\/explorer\/account\/xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
   "version":"12.1",
   "newNodeVersionAvailable":false,
   "nodeMonitorVersion":"1.4.2",
   "currentBlock":8361435,
   "uncheckedBlocks":1937,
   "blockSync":100,
   "numPeers":689,
   "accBalanceMnano":0,
   "accBalanceRaw":0,
   "accPendingMnano":0,
   "accPendingRaw":0,
   "repAccount":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
   "repAccountShort":"xrb_1f56s...89ehj",
   "repAccountUrl":"https:\/\/nano.meltingice.net\/explorer\/account\/xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
   "votingWeight":2948.5985790953,
   "systemLoad":1.65,
   "systemUptime":"1 days, 20 hrs, 40 mins",
   "usedMem":318,
   "totalMem":992,
   "nanoNodeName":"dbachm123-nanoNode",
   "nodeNinja":{  
      "account":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
      "lastVoted":"2018-04-23T17:54:49.640Z",
      "alias":"dbachm123's Nano Node",
      "description":"This is an awesome Nano node",
      "location":"DigitalOcean, Germany ",
      "website":"http:\/\/138.197.179.164\/",
      "uptime":98.088235294118,
      "monitor":{  
         "sync":100,
         "url":"http:\/\/138.197.179.164\/",
         "version":"12.1",
         "blocks":8361434
      },
      "delegators":20,
      "votingweight":2.8186967460668e+33
   }
}
```

# Description

## nanoNodeAccount

```
{  
   "nanoNodeAccount":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj"
}
```

The account of the Nano node being monitored. 

_Since version 1.3.6_


## nanoNodeAccountShort

```
{  
   "nanoNodeAccountShort":"xrb_1f56s...89ehj"
}
```

Short address of the account of the Nano node being monitored. 

_Since version 1.3.6_

## nanoNodeAccountUrl

```
{  
   "nanoNodeAccountUrl":"https:\/\/nano.meltingice.net\/explorer\/account\/xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj"
}
```

URL of block explorer showing information about the account of the monitored Nano node. 

_Since version 1.3.6_


## version

```
{  
    "version":"12.1"
}
```

Software version of the monitored Nano node. 

_Since version 1.3.6_


## newNodeVersionAvailable

```
{  
    "newNodeVersionAvailable":false
}
```

Indicator for a new available version of the Nano node software. 

_Since version 1.4.0_

## nodeMonitorVersion

```
{  
    "nodeMonitorVersion":"1.4.2"
}
```

Version of the Nano node monitor. 

_Since version 1.4.2_
   
  

   "currentBlock":8361435,
   "uncheckedBlocks":1937,
   "blockSync":100,
   "numPeers":689,
   "accBalanceMnano":0,
   "accBalanceRaw":0,
   "accPendingMnano":0,
   "accPendingRaw":0,
   "repAccount":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
   "repAccountShort":"xrb_1f56s...89ehj",
   "repAccountUrl":"https:\/\/nano.meltingice.net\/explorer\/account\/xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
   "votingWeight":2948.5985790953,
   "systemLoad":1.65,
   "systemUptime":"1 days, 20 hrs, 40 mins",
   "usedMem":318,
   "totalMem":992,
   "nanoNodeName":"dbachm123-nanoNode",
   "nodeNinja":{  
      "account":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj",
      "lastVoted":"2018-04-23T17:54:49.640Z",
      "alias":"dbachm123's Nano Node",
      "description":"This is an awesome Nano node",
      "location":"DigitalOcean, Germany ",
      "website":"http:\/\/138.197.179.164\/",
      "uptime":98.088235294118,
      "monitor":{  
         "sync":100,
         "url":"http:\/\/138.197.179.164\/",
         "version":"12.1",
         "blocks":8361434
      },
      "delegators":20,
      "votingweight":2.8186967460668e+33
   }