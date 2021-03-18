# profil .xml file
fsuae-launcher use .xml file to define profil. Profil are use to give some info about the .fs-uae you want to use. those file need to be in the `fsuaeLauncherData/profil` directory. Unless the config.xml, those file don't need a specific name: every .xml you put here will be load as a profil config file
## .xml element:
every path begin at `fsuaeLauncherData/profil/`

`Name`: profil name\
`Desc`: profil description\
`Cover`: path to a image that illustrate the profil, image with a 16:9 ratio work better\
`FsuaeConf`: path to the .fs-uae file to use
## example:
```
<?xml version="1.0" encoding="utf-8" ?>
<config>
  <Name>empty</Name>
  <Desc>just a empty profil</Desc>
  <Cover>cover/empty.png</Cover>
  <FsuaeConf>confFile/empty.fs-uae</FsuaeConf>
</config>
```