nRF uses 
`err_code = ble_advdata_set(&advdata, &scanrsp);` to set the **advertising** and **scan response** parameters.  

`#define NUS_BASE_UUID                  {{0x9E, 0xCA, 0xDC, 0x24, 0x0E, 0xE5, 0xA9, 0xE0, 0x93, 0xF3, 0xA3, 0xB5, 0x00, 0x00, 0x40, 0x6E}}`  

`advdata.name_type               = BLE_ADVDATA_FULL_NAME;`  
`advdata.include_appearance      = false;`  
`advdata.flags                   = BLE_GAP_ADV_FLAGS_LE_ONLY_LIMITED_DISC_MODE; //== 0x04 | 0x01`  

04-3E-1D-02-01-00-01-93-E8-B6-26-B3-DC-11-0D-09-4E-65-77-64-69-63-6B-5F-55-41-52-54-02-01-05-CC  
04-3E-1E-02-01-04-01-93-E8-B6-26-B3-DC-12-11-07-9E-CA-DC-24-0E-E5-A9-E0-93-F3-A3-B5-01-00-40-6E-CC  
### Indirect Advertisement
04-3E-1D-02-01-00-01- **_93-E8-B6-26-B3-DC_** -(11)-(0D-09- **_4E-65-77-64-69-63-6B-5F-55-41-52-54_**) -(02-01-**_05_**)-CC  
EventType: BTLE_REPORT_TYPE_ADV_IND,  
AddressType: BTLE_ADDR_TYPE_RANDOM, DeviceAddress: **_0xDCB326B6E893_**,  
DataLength: 17, Data: CompleteLocalName:**_Newdick_UART_** Flags:LimitedDiscoverable, BrEdrNotSupported  
RSSI: -52dBm,  

From Section 11 of BTSpec 4.0 Vol3 p375 (1735/2302) ADVERTISING AND SCAN RESPONSE DATA FORMAT  
there are 2 AD structures, 1: 0x09-CompleteLocalName, and 2: 0x01-Flags  
### Scan Response
04-3E-1E-02-01-04-01-**_93-E8-B6-26-B3-DC_**-(12)-(11-07-**_9E-CA-DC-24-0E-E5-A9-E0-93-F3-A3-B5-01-00-40-6E_**)-CC
EventType: BTLE_REPORT_TYPE_SCAN_RSP,  
AddressType: BTLE_ADDR_TYPE_RANDOM, DeviceAddress: 0xDCB326B6E893,  
DataLength: 18, Data: ServicesCompleteListUuid128:0x6E400001B5A3F393E0A9E50E24DCCA9E   
RSSI: -52dBm,  

Line  
Line  
Line  
Line  
Line  
Line  
[END] 