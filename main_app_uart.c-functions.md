### Main Call Structure

* main -> ble_stack_init();  
 * Initiaize the SoftMachine 
 * softdevice_ble_evt_handler_set(**_ble_evt_dispatch_**);  // Subscribe for BLE events.

* main -> void uart_init(void)  
 * //Sets pins, baud rate etc
 * APP_UART_FIFO_INIT( ..., **uart_event_handle** , ...) // Set callback for On-Data-From-Uart

* main -> bsp_init(BSP_INIT_LED | BSP_INIT_BUTTONS, APP_TIMER_TICKS(100, APP_TIMER_PRESCALER), NULL);  
  * // LEDs Buttons, Timers setup

* main -> bsp_buttons_enable(1 << WAKEUP_BUTTON_ID);
  * // If Button1 is pressed ....

* main -> void gap_params_init(void)
 * sd_ble_gap_device_name_set _("Nordic_UART" etc)_
 * sd_ble_gap_appearance_set _( 0x0000 No appearance )_
 * sd_ble_gap_ppcp_set _(connection interval etc)_

* main -> void services_init(void)
 * ble_nus_init(&m_nus, &nus_init); **Sets nus_data_handler(...) -> app_uart_put(p_data[i])**

* main -> void advertising_init(void)
 * ble_advdata_set(&advdata, &scanrsp); _(Sets Advert type, and Scan response　data)_

* main -> conn_params_init();
 * ble_conn_params_init(&cp_init)
   * cp_init.evt_handler = **on_conn_params_evt**;
    * cp_init.error_handler = **conn_params_error_handler**;
    
* main -> sec_params_init();
 * void sec_params_init(void) // set Security Parameters

* printf("%s",start_string);

* main -> advertising_start();
    
* Loop ( power_manage(); )

### Events
void **uart_event_handle**(...)  
 * On Rx Data, add to buf -> Send Out **_ble_nus_string_send_** (&m_nus, data_array, index) 

void **ble_evt_dispatch**(ble_evt_t * p_ble_evt)  
 *   ble_conn_params_on_ble_evt(p_ble_evt);
  * BLE_GAP_EVT_CONNECTED: on_connect(p_ble_evt);
  * BLE_GAP_EVT_DISCONNECTED: on_disconnect(p_ble_evt); -> m_conn_params_config.error_handler()
  * BLE_GATTS_EVT_WRITE: on_write(p_ble_evt); -> conn_params_negotiation [Start Notify, or Error processing]
  * BLE_GAP_EVT_CONN_PARAM_UPDATE: on_conn_params_update(p_ble_evt);

 *   ble_nus_on_ble_evt(&m_nus, p_ble_evt);
  * BLE_GAP_EVT_CONNECTED: on_connect(p_nus, p_ble_evt); -> Set Handle Number
  * BLE_GAP_EVT_DISCONNECTED: on_disconnect(p_nus, p_ble_evt); -> Handle Number = INVALID
  * BLE_GATTS_EVT_WRITE: on_write(p_nus, p_ble_evt);
    * -> handle==cccd_handle -> p_nus->is_notification_enabled set
    * -> handle==value_handle -> p_nus->data_handler(... data out uart )

 *   on_ble_evt(p_ble_evt);  
  * BLE_GAP_EVT_CONNECTED:
            err_code = bsp_indication_set(BSP_INDICATE_CONNECTED);
            APP_ERROR_CHECK(err_code);
            m_conn_handle = p_ble_evt->evt.gap_evt.conn_handle;
            break;
            
  * BLE_GAP_EVT_DISCONNECTED:
            err_code = bsp_indication_set(BSP_INDICATE_IDLE);
            APP_ERROR_CHECK(err_code);
            m_conn_handle = BLE_CONN_HANDLE_INVALID;
            advertising_start();
            break;
            
  * BLE_GAP_EVT_SEC_PARAMS_REQUEST:
            s_sec_keyset.keys_periph.p_enc_key = NULL;
            err_code = sd_ble_gap_sec_params_reply(m_conn_handle, 
                                                   BLE_GAP_SEC_STATUS_SUCCESS, 
                                                   &m_sec_params,
                                                   &s_sec_keyset);
            APP_ERROR_CHECK(err_code);
            break;
            
  * BLE_GATTS_EVT_SYS_ATTR_MISSING:
            err_code = sd_ble_gatts_sys_attr_set(m_conn_handle, NULL, 0, 0);
            APP_ERROR_CHECK(err_code);
            break;

  * BLE_GAP_EVT_AUTH_STATUS:
            // TODO: Adoptation to s110v8.0.0, is this needed anymore ?
            break;
            
  * BLE_GAP_EVT_SEC_INFO_REQUEST:
            if (s_sec_keyset.keys_periph.p_enc_key != NULL)
            {
                p_enc_info = &s_sec_keyset.keys_periph.p_enc_key->enc_info;
                err_code = sd_ble_gap_sec_info_reply(m_conn_handle, p_enc_info, NULL, NULL);
                APP_ERROR_CHECK(err_code);
            }
            else
            {
                // No keys found for this device.
                err_code = sd_ble_gap_sec_info_reply(m_conn_handle, NULL, NULL, NULL);
                APP_ERROR_CHECK(err_code);
            }
            break;

  * BLE_GAP_EVT_TIMEOUT:
            if (p_ble_evt->evt.gap_evt.params.timeout.src == BLE_GAP_TIMEOUT_SRC_ADVERTISING)
            { 
                err_code = bsp_indication_set(BSP_INDICATE_IDLE);
                APP_ERROR_CHECK(err_code);
                // Configure buttons with sense level low as wakeup source.
                err_code = bsp_buttons_enable(1 << WAKEUP_BUTTON_ID);
                APP_ERROR_CHECK(err_code);
                // Go to system-off mode (this function will not return; wakeup will cause a reset).
                err_code = sd_power_system_off();    
                APP_ERROR_CHECK(err_code);
            }
            break


[END]