# Compression API

## Deflate (Compress)
```c
var blob = pdistd::MBlob(data);
var compressed = pdistd::Deflate(blob);

// It is good practice to then encode it into a string
var encoded = pdistd::EncodeBase64(compressed);
````

## Inflate (Decompress)
```c
// var data = pdistd::DecodeBase64(str);

var blob = pdistd::MBlob(data);
var decompressed = pdistd::Inflate(blob);
```

## Deflate/Encrypt Async
```c
var worker = pdistd::DeflateEncryptAsync(path, false);
while (!worker.done)
    yield;

if (worker.result)
{
   // ..
}
```
