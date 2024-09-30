[docs](https://github.com/bruno-beloff/docs/wiki) > 
[software repositories](https://github.com/bruno-beloff/docs/wiki/Software-repositories) > 
[scs_mfr](https://github.com/bruno-beloff/scs_mfr/wiki) > 
[commands](https://github.com/bruno-beloff/scs_mfr/wiki/=-Commands) > 
[system identity](https://github.com/bruno-beloff/scs_mfr/wiki/=-Commands#system-identity)
***


#### DESCRIPTION
The shared_secret utility generates a digest key / password used by the CognitoDevices security subsystem.

When the shared secret is generated, the utility attempts to update its CognitoDevices record. When a shared secret is generated for the first time on a new device, this update should be inhibited using the --ignore-credentials flag.


#### SYNOPSIS
shared_secret.py [{ -g [-i] | -d }] [-v]

| Options |   |
|:--------|---|
| --version | show program's version number and exit | 
| -h, --help | show this help message and exit |
| -g, --generate | set shared secret |
| -i, --ignore-credentials | do not attempt to update credentials |
| -d, --delete | delete the shared secret |
| -v, --verbose | report narrative to stderr |

#### EXAMPLES
```
./shared_secret.py -g
```

#### DOCUMENT EXAMPLE
> {"key": "sxBhncFybpbMwZUa"}

#### FILES
~/SCS/conf/shared_secret.conf

#### SEE ALSO
[scs_dev/control_receiver](../../scs_dev/wiki/control_receiver)  
  
[scs_mfr/cognito_device_credentials](cognito_device_credentials)  
