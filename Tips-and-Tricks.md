## Special characters

When trying to pass special characters to `ferry-cli`'s arguments, such as when passing a template variable to a scope creation call, escape the special characters, such as `$` or `"` with a `\`.

An example is the following:

```shell
$ ferry-cli -e createCapabilitySet --setname=mysetname --pattern="compute.cancel,storage.create:/persistent/users/${uid}"
``` 
should be
```shell
$ ferry-cli -e createCapabilitySet --setname=mysetname --pattern="compute.cancel,storage.create:/persistent/users/\${uid}"
```