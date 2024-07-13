# Locale/Language API

[< MLocale Reference Class >](https://nenkai.github.io/GTAdhocAPI/html/classpdistd_1_1_m_locale.html)

## Get Current Language

```c
var lang = main::pdistd::MLocale::getLanguage();
if (lang == "JP")
{
    // ...
}
```

## Set Language
```c
pdistd::MLocale::setLanguage("GB");
```

## Get Orginal Suffix
```c
var suffix = pdistd::MLocale::getOrdinalSuffix(num);
```
