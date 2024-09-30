[docs](https://github.com/bruno-beloff/docs/wiki) > 
[software repositories](https://github.com/bruno-beloff/docs/wiki/Software-repositories) > 
[scs_mfr](https://github.com/bruno-beloff/scs_mfr/wiki) > 
[commands](https://github.com/bruno-beloff/scs_mfr/wiki/=-Commands) > 
[DEF EEPROM management](https://github.com/bruno-beloff/scs_mfr/wiki/=-Commands#dfe-eeprom-management)
***


#### DESCRIPTION
The dfe_id utility is used to read the vendor, product ID and product UUID fields from the EEPROM on a
South Coast Science digital front-end (DFE) board.

DFE boards conform to Raspberry Pi HAT and BeagleBone Cape standards, as appropriate, and have differing fields, as
required by the respective standards.

#### SYNOPSIS
dfe_id.py

#### EXAMPLES
```
./dfe_id.py
```

#### DOCUMENT EXAMPLE
> {"vendor": null, "product": null, "product_id": null, "product_ver": null, "uuid": null}

#### SEE ALSO
[scs_mfr/eeprom_read](eeprom_read)  
[scs_mfr/eeprom_write](eeprom_write)  

#### BUGS
The utility is not currently functional on BeagleBone systems.
