# Utils (PDI Standard)

[< Reference Module >](https://nenkai.github.io/GTAdhocAPI/html/classpdistd_1_1____module____.html)

## Get Player Name (Console)
```c
var player_name = pdistd::getPlayerName();
```

## Get Command Line Arguments

```c
var args = pdistd::GetArgs();
```

## Get Game Boot Attributes
```c
var flags = pdistd::GetGameBootAttribute();
if (flags & pdistd::GameBootAttribute::...)
{
    // ...
}
```

## Get File System Version
```c
var version = pdistd::GetFileSystemVersion(); // Always returns 0 for fsroot
```

## Delay Thread
```c
pdistd::DelayThread(ms);
```

## Crash/Exit
```c
pdistd::Crash(message);
pdistd::Exit(exit_code);
```

## Base64 Decode/Encode
```c
var encoded = pdistd::EncodeBase64(data);
var decoded = pdistd::DecodeBase64(encoded);
```