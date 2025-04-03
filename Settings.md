Quail settings are available under `Quail -s` or `Quail --settings`. Some of them can also be set during installation.

A setting can be changed with the following: `Quail -s [key] [value]`.

`isWideCharacters`
> **AVAILABLE IN THE INSTALLER**

> This option is by default set to `true`. If set as `false` the preferred console will use the char format instead of wide char format. Displaying text in such a way is not recommended as the text is being squeezed to fit 8 bits instead of 16. However, it may be necessary for users using consoles that do not display c16 text properly.