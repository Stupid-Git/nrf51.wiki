

What Advertising should I use?  
[https://sites.google.com/a/gclue.jp/ble-docs/advertising-1/advertising#TOC-Ad-Type](https://sites.google.com/a/gclue.jp/ble-docs/advertising-1/advertising#TOC-Ad-Type)

`#define BLE_GAP_ADV_TYPE_ADV_IND          0x00   /* Connectable undirected. */`  
`#define BLE_GAP_ADV_TYPE_ADV_DIRECT_IND   0x01   /* Connectable directed. */`  
`#define BLE_GAP_ADV_TYPE_ADV_SCAN_IND     0x02   /* Scannable undirected. */`  
`#define BLE_GAP_ADV_TYPE_ADV_NONCONN_IND  0x03   /* Non connectable undirected. */`  

BTSpec4.0 [Vol3] page 401 Section 18 Advertising Formats

  
### 18.1 FLAGS  

| Value | Description | Bit | InformationBoard |
|-------|-------------|-----|------------------|
| 0x01  | Flags       |  0  | LE Limited Discoverable Mode|
|       |             | 1   | LE General Discoverable Mode |
|       |             | 2   | BR/EDR Not Supported (i.e. bit 37 of LMP Extended Feature bits Page 0)|
|       |             | 3   | Simultaneous LE and BR/EDR to Same Device Capable (Controller) (i.e. bit 49 of LMP Extended Feature bits Page 0)|
|       |             | 4   | Simultaneous LE and BR/EDR to Same Device Capable (Host) (i.e. bit 66 of LMP Extended Feature bits Page 1) |
|       |             | 5..7| Reserved |
  
### 18.2 SERVICE  
|Value | Description | Information |
|---|---|---|
|0x02  |  16-bit Service UUIDs |   More 16-bit UUIDs available  |
|0x03  |  16-bit Service UUIDs |   Complete list of 16-bit UUIDs available  |
|0x04  |  32-bit Service UUIDs |   More 32-bit UUIDs available  |
|0x05  |  32-bit Service UUIDs |   Complete list of 32-bit UUIDs available  |
|0x06  | 128-bit Service UUIDs |   More 128-bit UUIDs available  |
|0x07  | 128-bit Service UUIDs |   Complete list of 128-bit UUIDs available|


### 18.3 LOCAL NAME
|Value | Description | Information |
|---|---|---|
|0x08 |Local Name |Shortened local name|
|0x09 |Local Name |Complete local name|

###18.4 TX POWER LEVEL
|Value | Description | Information        |
|---|------|---------|
|0x0A |TX Power Level   (1 byte)| 0xXX:-127 to +127dBm Note: when the TX Power Level tag is not present, the TX power level of the packet is unknown.|


  
  
  
---STUFF---  

| Board | Supplier | MCU (cpu) | Radio | Family | Vendor | Status |
|-------|----------|-----------|-------|--------|--------|--------|
| [galileo](https://github.com/RIOT-OS/RIOT/wiki/Board:-Intel-Galileo) | intel | quark | IEEE 802.3 | x86 | Intel | on ice |
| betty | various suppliers | LPC2220 | cc1100 | [ARM7](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | NXP | planned |
||

"Supplier" denotes a source for purchasing, "Vendor" is the MCU manufacturer (i.e. the source for data sheets).
