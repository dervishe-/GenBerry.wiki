## Fix your keyboard layout

To fix the keyboard layout on the built system, you have two possibilities:
1. Use the CLI option `-k` with the appropriate country code. Default is `fr`
2. Use the [config file](../blob/develop/Configs/GenBerry.cfg) and modify the `KEYMAPS` variable. With this way, you can reduce the length of the CLI ;)

## Fix your locale

The several values for the locale can be specified in the same [config file](../blob/develop/Configs/GenBerry.cfg) with the `LOCALES` variable.
Actually, the default values are:
```
C.UTF8 UTF-8
en_US ISO-8859-1
en_US.UTF-8 UTF-8
fr_FR.UTF-8 UTF-8
fr_FR ISO-8859-1
```

## Fix your timezone

Here again two possibilities:
1. You can fix it with the CLI option `-t` with a valid timezone. Default value: `Europe/Paris`
2. You can fix it in the [config file](../blob/develop/Configs/GenBerry.cfg), using the `TZ` variable.

