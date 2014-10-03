# Python development

## Get version
```
import pyesedb

pyesedb.get_version()
```

## Open file
```
import pyesedb

esedb_file = pyesedb.file()

esedb_file.open("Windows.edb")

esedb_file.close()
```

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pyesedb

file_object = open("Windows.edb", "rb")

esedb_file = pyesedb.file()

esedb_file.open_file_object(file_object)

esedb_file.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pyesedb

help(pyesedb)
help(pyesedb.file)
```

