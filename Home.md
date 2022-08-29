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
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/zexiang.huang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/zexiang.huang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:等线;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:等线;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;
	background:#F4B084;
	mso-pattern:black none;}
.xl66
	{color:#333333;
	font-size:14.0pt;
	font-family:Helvetica;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;}
.xl68
	{border:.5pt solid windowtext;
	background:#F4B084;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{color:#333333;
	font-size:14.0pt;
	font-family:Helvetica;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl70
	{color:#333333;
	font-size:14.0pt;
	font-family:Helvetica;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl71
	{color:#333333;
	font-size:14.0pt;
	font-family:SimSun;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl72
	{color:#2D3037;
	font-size:16.0pt;
	font-family:"Helvetica Neue";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:等线;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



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



</body>

</html>

