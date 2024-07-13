# XML API

## XML Parsing

>[!WARNING]
>This API was introduced **after GT4**.
>
>Only parsing is supported.

```c
// Load xml from source
var xml = main::pdistd::MXml();
xml.parse(xml_data);

// Navigate/Iterate through nodes
var dom = xml.result;
var xml_nodes = dom[node_name];
foreach (var node in xml_nodes)
{
    // ...
}
```