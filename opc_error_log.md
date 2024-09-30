[docs](https://github.com/bruno-beloff/docs/wiki) > 
[software repositories](https://github.com/bruno-beloff/docs/wiki/Software-repositories) > 
[scs_mfr](https://github.com/bruno-beloff/scs_mfr/wiki) > 
[commands](https://github.com/bruno-beloff/scs_mfr/wiki/=-Commands) > 
[logging](https://github.com/bruno-beloff/scs_mfr/wiki/=-Commands#logging)
***


#### DESCRIPTION
The opc_error_log utility is used to view, trim or delete the OPC error log.

#### SYNOPSIS
opc_error_log.py [{ -t | -d }] [-i INDENT] [-v]

| Options |   | 
|:--------|---|
| --version | show program's version number and exit |
| -h, --help | show this help message and exit |
| -t, --trim | trim older entries |
| -d, --delete | delete the log |
| -i INDENT, --indent=INDENT | pretty-print the output with INDENT |
| -v, --verbose | report narrative to stderr |

#### EXAMPLES
```
./opc_error_log.py -v | node.py -vs
```

#### DOCUMENT EXAMPLE
> [{"rec": "2024-01-10T11:55:45Z", "cause": "checksum error"}]

#### FILES
~/SCS/log/opc_error_log.csv


#### SEE ALSO
[scs_dev/particulates_sampler](../../scs_dev/wiki/particulates_sampler)  
