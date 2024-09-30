[docs](https://github.com/bruno-beloff/docs/wiki) > 
[software repositories](https://github.com/bruno-beloff/docs/wiki/Software-repositories) > 
[scs_mfr](https://github.com/bruno-beloff/scs_mfr/wiki)
***


### Command groups
Command-line utilities within the scs_mfr package fall into the following categories:

#### _**System identity**_
These utilities are used to specify the host identity on the local area network and visual display, establish a challenge-response regime, and set the identity of the system on a messaging infrastructure.

* [cognito_device_credentials](cognito_device_credentials)  
* [display_conf](display_conf)  
* [host_id](host_id)  
* [shared_secret](shared_secret)  
* [system_id](system_id)  

#### _**Calibration**_
These utilities are used to set or update calibration values for individual sensors. The calibration values are used for data interpretation.

* [afe_baseline](afe_baseline)  
* [afe_calib](afe_calib)  
* [fuel_gauge_calib](fuel_gauge_calib)  
* [gas_baseline](gas_baseline)  
* [mpl115a2_calib](mpl115a2_calib)  
* [pt1000_calib](pt1000_calib)  
* [scd30_baseline](scd30_baseline)  
* [vcal_baseline](vcal_baseline)  

#### _**Configuration**_
These utilities are used to specify the sensor configuration: which sensors are present, and of what type or model.

* [configuration](configuration)  
* [git_pull](git_pull)  
* [gps_conf](gps_conf)  
* [interface_conf](interface_conf)  
* [pressure_conf](pressure_conf)  
* [opc_conf](opc_conf)  
* [opc_firmware_conf](opc_firmware_conf)  
* [opc_version](opc_version)  
* [provision_new_root](provision_new_root)  
* [provision_new_scs](provision_new_scs)  
* [provision_service_scs](provision_service_scs)  
* [psu_conf](psu_conf)  
* [scd30_conf](scd30_conf)  
* [sht_conf](sht_conf)  

#### _**Logging**_
These utilities are used to interrogate sensor driver logs.

* [opc_error_log](opc_error_log)  

#### _**Greengrass integration**_
These utilities are used to specify connections to the Greengrass subsystem.

* [gas_model_conf](gas_model_conf)  
* [pmx_model_conf](pmx_model_conf)  

#### _**Scheduling**_
This utility is used to specify the sensing regime: the frequency of sensing operations, and whether or not averaging
takes place before sense data is published.

* [schedule](schedule)  

#### _**Time**_
These utilities are used to manage a real-time clock (if present) and set the reported time zone of the device.

* [rtc](rtc)  
* [timezone](timezone)  

#### _**Comms**_
This utility are used to control communications options.

* [modem](modem)  
* [mqtt_conf](mqtt_conf)  

#### _**AirNow-I data infrastructure**_
This utility enables an AirNow-I identity to be recorded. The AirNow-I identity should be accessed remotely by the MQTT control functions.

* [airnow_site_conf](airnow_site_conf)  

#### _**AWS data infrastructure**_
These utilities are used to configure the identity of the device, together with its messaging topics, on an Amazon Web
Services (AWS) data infrastructure.

* [aws_client_auth](aws_client_auth)  
* [aws_project](aws_project)  
* [aws_group_setup](aws_group_setup)  
* [aws_identity](aws_identity)  
* [aws_deployment](aws_deployment)  

#### _**File-based data management**_
These utilities are used to store and retrieve data in comma-separated value (CSV) format, and to translate between CSV
and JSON formats.

* [csv_logger_conf](csv_logger_conf)
* [csv_reader](csv_reader)
* [csv_writer](csv_writer)

#### _**DFE EEPROM management**_
These utilities are used to read and write to the South Coast Science digital front-end (DFE) EEPROM. The EEPROM is used to assert the DFE identity and system requirements, according to either BeagleBone Cape or Raspberry Pi HAT standards.

* [dfe_id](dfe_id)
* [eeprom_read](eeprom_read)
* [eeprom_write](eeprom_write)

#### _**Test**_
This utility is used to test the digital front-end (DFE) board in a manufacturing setting.

* [dfe_test](dfe_test)  
