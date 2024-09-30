[docs](https://github.com/bruno-beloff/docs/wiki) > 
[software repositories](https://github.com/bruno-beloff/docs/wiki/Software-repositories) > 
[scs_mfr](https://github.com/bruno-beloff/scs_mfr/wiki)
***

The following is a subset of the device configuration commands. This list is relevant where a new device is being provisioned and its hardware configuration is identical to the master from which it is cloned.
  
_Services should not be running while provisioning is taking place._ 

### Part 3: Calibration

Specify the initial calibration of the relevant components. Baselines should be set to zero initially, then set to correct values after soak test:

**3.2** ./[timezone](timezone).py -s ZONE  
**3.3** ./[afe_calib](afe_calib).py { -a SERIAL_NUMBER | -s SERIAL_NUMBER YYYY-MM-DD }  
**3.8** ./[fuel_gauge_calib](fuel_gauge_calib).py -z D  


### Part 4: Communication

Generate a shared secret and the device identity on the network, together with device authentication (for AWS or OpenSensors). Finally, specify the sampling schedule:

**4.3** ./[shared_secret](shared_secret).py -g  
**4.4** ./[system_id](system_id).py -va  
**4.5** ./[aws_project](aws_project).py -vs ORG GROUP LOCATION  


### Part 5: AWS Greengrass
Configure the device identity within AWS Greengrass, and configure the contents of the Greengrass deployment:

_Required if upgrading from pre-model configurations:_  
  
**5.1** ./[gas_model_conf](gas_model_conf).py  
**5.2** ./[pmx_model_conf](pmx_model_conf).py  

_To be run as root. The greengrass service should not be running at this time:_

**5.3** [aws_identity](aws_identity) -sv  
**5.4** [aws_group_setup](aws_group_setup) -vsmfi4


### Part 6: Enabling
Enable services and synchronise with the AWS Greengrass cloud:

_To be run as root:_

```
rm /usr/local/etc/scs_machine_uncommissioned

systemctl start scs_greengrass.service
```

_To be run as scs. The greengrass service should must be running:_

**5.5** ./[aws_deployment](aws_deployment).py -vwi4  

_To be run as root:_

```
systemctl enable scs_*

shutdown now
```
