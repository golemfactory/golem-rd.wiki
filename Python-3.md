If we decided one day to migrate to Python 3 there may be following problems:
* `implements` from `zope.interface` is no longer supported (It was used in `tcpnetwork` in `FileProducer` and `FileConsumer`). We may want to change it to decorator `implementer` from `zope.interface`. 
* change `exec` methods in `vm`, ie use `exec(src_code, scope)` instead of `exec src_code in scope`
* change `print`
* change lambda with tuple notations in `sync` in `taskconnectionshelper`, ie use `lambda y, z:` instead of `lambda(y, z)`. 
* change `itertools.izip` to `zip`. 
* change `cPickles` to `pickles` 