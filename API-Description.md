# Table of Contents

- [Overview](#overview)
- [Description](#description)
  * [nanoNodeAccount](#nanonodeaccount)
  * [nanoNodeAccountShort](#nanonodeaccountshort)
  * [nanoNodeAccountUrl](#nanonodeaccounturl)
  * [version](#version)
  * [newNodeVersionAvailable](#newnodeversionavailable)
  * [nodeMonitorVersion](#nodemonitorversion)
  * [currentBlock](#currentblock)
  * [uncheckedBlocks](#uncheckedblocks)
  * [blockSync](#blocksync)
  * [numPeers](#numpeers)
  * [accBalanceMnano](#accbalancemnano)
  * [accBalanceRaw](#accbalanceraw)
  * [accPendingMnano](#accpendingmnano)
  * [accPendingRaw](#accpendingraw)
  * [repAccount](#repaccount)
  * [repAccountShort](#repaccountshort)
  * [repAccountUrl](#repaccounturl)
  * [votingWeight](#votingweight)
  * [systemLoad](#systemload)
  * [systemUptime](#systemuptime)
  * [usedMem](#usedmem)
  * [totalMem](#totalmem)
  * [nanoNodeName](#nanonodename)
  * [nodeLocation](#nodeLocation)
  * [nodeNinja](#nodeninja)
  * [currency](#currency)
  * [currencySymbol](#currencySymbol)


***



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
   
  
## currentBlock

```
{  
   "currentBlock":8361435
}
```

The latest block that your node has synced.

_Since version 1.3.6_
   

## uncheckedBlocks

```
{  
   "uncheckedBlocks":1937
}
```

The number of blocks that are currently not in the local ledger. At normal operation this should be less than 1000 but can increase over time.

_Since version 1.3.6_
   
## blockSync

```
{  
    "blockSync":100
}
```

Sync status of the monitored Nano node in percent.

_Since version 1.4.0_

   
## numPeers

```
{  
    "numPeers":689
}
```

The number of neighbor nodes that this node is connected to.

_Since version 1.3.6_

   
## accBalanceMnano

```
{  
   "accBalanceMnano":0
}
```

Account balance in Nano. 

_Since version 1.3.6_


## accBalanceRaw

```
{  
   "accBalanceRaw":0
}
```

Account balance in Raw. 

_Since version 1.3.6_


## accPendingMnano

```
{  
   "accPendingMnano":0
}
```

Pending account balance in Nano. 

_Since version 1.3.6_


## accPendingRaw

```
{  
   "accPendingRaw":0
}
```

Pending account balance in Raw. 

_Since version 1.3.6_


## repAccount

```
{  
   "repAccount":"xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj"
}
```

Account of the representative of the monitored Nano node. 

_Since version 1.3.6_


## repAccountShort

```
{  
   "repAccountShort":"xrb_1f56s...89ehj"
}
```

Short account of the representative of the monitored Nano node. 

_Since version 1.3.6_

## repAccountUrl

```
{  
   "repAccountUrl":"https:\/\/nano.meltingice.net\/explorer\/account\/xrb_1f56swb9qtpy3yoxiscq9799nerek153w43yjc9atoaeg3e91cc9zfr89ehj"
}
```

URL of block explorer showing information about the representative account of the monitored Nano node. 

_Since version 1.3.6_
   

## votingWeight

```
{  
      "votingWeight":2948.5985790953
}
```

The combined balances of all accounts who set up their representative to the monitored node's address. This is determining the voting power of the node account in the whole Nano network.

_Since version 1.3.6_


## systemLoad

```
{  
   "systemLoad":1.65
}
```

The [load](https://askubuntu.com/questions/532845/what-is-system-load/532860#532860) of the system. 

_Since version 1.3.6_


## systemUptime

```
{  
   "systemUptime":"1 days, 20 hrs, 40 mins"
}
```

System uptime. 

_Since version 1.3.6_

## usedMem

```
{  
   "usedMem":318
}
```

Amount of used memory in MB. 

_Since version 1.3.6_


## totalMem

```
{  
   "totalMem":992
}
```

Amount of total memory installed in MB. 

_Since version 1.3.6_


## nanoNodeName

```
{  
   "nanoNodeName":"dbachm123-nanoNode"
}
```

Name of the monitored Nano node. 

_Since version 1.3.6_

## nodeLocation

```
{  
   "nodeLocation":"Germany"
}
```

Location of the monitored Nano node. 

_Since version 1.4.6_



## nodeNinja

```
{  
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

A JSON struct containing the [API response of Nano Node Ninja](https://nanonode.ninja/api).

_Since version 1.4.0_

## currency

```
{  
   "currency":"nano"
}
```

Currency of the monitored node, e.g. nano or banano.

_Since version 1.4.6_

## currencySymbol

```
{  
   "currencySymbol":"NANO"
}
```

Currency symbol of the monitored node, e.g. NANO or BANANO.

_Since version 1.4.6_


