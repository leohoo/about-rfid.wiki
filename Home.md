Welcome to the about-rfid wiki!

Data samples
-----------------
- 96bit: 340030352db024143c4c80c4f924
- 128bit: 40001100050000347773635566354b5a0000

Protocol Control
------------------
https://rfid4u.com/rfid-basics-resources/epc-gen2-memory/

|Bits|Field|Description|Where Specified|
|---------|---|---|---|
|10h – 14h&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Length|Represents the number of 16-bit words comprising the PC field and the EPC field (below). See discussion in Section 15.1.1 for the encoding of this field.|UHFC1G2 Standard|
|15h|User Memory Indicator (UMI)|Indicates whether the user memory bank is present and contains data.|UHFC1G2 Standard|
|16h|XPC Indicator (XI)|Indicates whether an XPC is present|UHFC1G2 Standard|
|17h|Toggle|If zero, indicates an EPCglobal application; in particular, indicates that bits 18h – 1Fh contain the Attribute Bits and the remainder of the EPC bank contains a binary encoded EPC.<br/>If one, indicates a non-EPCglobal application; in particular, indicates that bits 18h – 1Fh contain the ISO Application Family Identifier (AFI) as defined in [ISO15961] and the remainder of the EPC bank contains a Unique Item Identifier (UII) appropriate for that AFI.|UHFC1G2 Standard|
|18h – 1Fh <br/>(if toggle = 0) |Attribute Bits|Bits that may guide the handling of the physical object to which the tag is affixed. (Applies to Gen2 v 1.x tags only.)|Section 11 of EPC C1G2 Tag Data Standard|
|18h – 1Fh <br/>(if toggle = 1) |AFI|An Application Family Identifier that specifies a non-EPCglobal application for which the remainder of the EPC bank is encoded|ISO 15961|

EPC header (8-bit)
------------------
https://www.epc-rfid.info/epc-binary-headers

SGTIN partition
------------------
https://www.epc-rfid.info/sgtin-partition-values

JAN code
--------
https://www.dsri.jp/jan/about_jan.html

EPC oss decoder
------------------
[EPC encoding and decoding library for java](https://github.com/jlcout/epctagcoder)

[Online Encoder/Decoder](http://www.kentraub.net/tools/tagxlate/EPCEncoderDecoder.html)
