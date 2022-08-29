# Tagee以太网数据仓库设计

***

## 设计目的
   目前公链数据处于野蛮增长期，市面上上百家公司处理数据，但是参差不齐，各家有自己的理解，对于数据的可复用性和指标口径的一致性非常差以及混乱。在这个大的背景下，tagee数据仓库应运而生，tagee致力于将公链数据自由交给web3公民，开启一段不一样的数据盛宴。让公链数据复用性，高质量，指标口径提升新的台阶。确保web3公民的数据语言一致。
***
##数仓架构 
<img width="412" alt="image" src="https://user-images.githubusercontent.com/111756902/187111591-195e06e3-3b65-4c9b-a9e8-21fa0181e4a5.png">

架构采取极简的数据层级，提升数据复用性，让公共的指标沉淀起来，开放到web3公民。

***
## 以太网数据仓库
### 原始数据ods
    一.区块数据block

字段 | 类型 | 描述
-- | -- | --
number | int | 区块号。当这个区块处于pending将会返回null。
hash | String | 区块的哈希串。当这个区块处于pending将会返回null。
parentHash | String | 字符串，32字节的父区块的哈希值。
nonce | String | 字符串，8字节。POW生成的哈希。当这个区块处于pending将会返回null。
sha3Uncles | String | 字符串，32字节。叔区块的哈希值。
logsBloom | String | 字符串，区块日志的布隆过滤器9。当这个区块处于pending将会返回null。
transactionsRoot | String | 字符串，32字节，区块的交易前缀树的根。
stateRoot | String | 字符串，32字节。区块的最终状态前缀树的根。
miner | String | 字符串，20字节。这个区块获得奖励的矿工。
difficulty | bigint | BigNumber类型。当前块的难度，整数。
totalDifficulty | bigint | BigNumber类型。区块链到当前块的总难度，整数。
extraData | String | 字符串。当前块的extra data字段。
size | int | Number。当前这个块的字节大小。
gasLimit | int | Number，当前区块允许使用的最大gas。
gasUsed | bigint | 当前区块累计使用的总的gas。
timestamp | bigint | Number。区块打包时的unix时间戳。
transactions | Array | 数组。交易对象。或者是32字节的交易哈希。
uncles | Array | 数组。叔哈希的数组。

