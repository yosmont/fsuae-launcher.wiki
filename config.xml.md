# config.xml
the main launcher config file is the config.xml, this file need to be in the `fsuaeLauncherData/` directory
## config.xml element:
### BGM:
music that will be played by the launcher, only .wav file can be use, path begin at `fsuaeLauncherData/bgm/`

`intro`: not used\
`loop`: path to the music file that will loop

### fsuae:
FS-UAE related settings

`installDir`: path to the fs-uae file's directory\
`exec`: path to the fs-uae executable from the installDir path

## default config.xml file:
```
<?xml version="1.0" encoding="utf-8" ?>
<config>
  <BGM>
    <intro>empty.wav</intro>
    <loop>empty.wav</loop>
  </BGM>
  <fsuae>
    <installDir>fsuae/</installDir>
    <exec>fs-uae.exe</exec>
  </fsuae>
</config>
```