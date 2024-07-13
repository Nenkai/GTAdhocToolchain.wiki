# Hashing/Crypto APIs

## CRC32 Hash
```c 
var crc32 = pdistd::CRC32(data);
```

## MD5 Hash
```c 
var md5_str = pdistd::MD5(data);
```

## Salsa Encryption/Decryption
```c
var key = "hello";
var enc = pdistd::Salsa20Encrypt(key, "hello");
var dec = pdistd::Salsa20Decrypt(key, enc);
```