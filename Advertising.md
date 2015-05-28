What Adertising should I use?  
[https://sites.google.com/a/gclue.jp/ble-docs/advertising-1/advertising#TOC-Ad-Type](https://sites.google.com/a/gclue.jp/ble-docs/advertising-1/advertising#TOC-Ad-Type)

`#define BLE_GAP_ADV_TYPE_ADV_IND          0x00   /* Connectable undirected. */`  
`#define BLE_GAP_ADV_TYPE_ADV_DIRECT_IND   0x01   /* Connectable directed. */`  
`#define BLE_GAP_ADV_TYPE_ADV_SCAN_IND     0x02   /* Scannable undirected. */`  
`#define BLE_GAP_ADV_TYPE_ADV_NONCONN_IND  0x03   /* Non connectable undirected. */`  

BTSpec4.0 [Vol3] page 401 Section 18 Advertising Formats

## 18.2 SERVICE  
**Value** | **Description**           |       **Information**  
0x02  |  16-bit Service UUIDs |   More 16-bit UUIDs available  
0x03  |  16-bit Service UUIDs |   Complete list of 16-bit UUIDs available  
0x04  |  32-bit Service UUIDs |   More 32-bit UUIDs available  
0x05  |  32-bit Service UUIDs |   Complete list of 32-bit UUIDs available  
0x06  | 128-bit Service UUIDs |   More 128-bit UUIDs available  
0x07  | 128-bit Service UUIDs |   Complete list of 128-bit UUIDs available


