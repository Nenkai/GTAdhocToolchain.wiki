# Dynamic Resource API

Sets/Gets engine dynamic resources.

## Set Value
```c
pdistd::MDynRes::setInt32(name, value);
pdistd::MDynRes::setFloat(name, value);
pdistd::MDynRes::setBool(name, value);
```

## Get Value
```c
var blob = pdistd::MDynRes::importBlob(res_name, res_size_name);
var value = pdistd::MDynRes::importInt32(res_name);
var value = pdistd::MDynRes::importFloat(res_name);
var value = pdistd::MDynRes::importString(res_name);
var value = pdistd::MDynRes::importBool(res_name);
```