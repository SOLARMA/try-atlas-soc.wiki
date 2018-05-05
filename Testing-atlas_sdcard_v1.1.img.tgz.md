### Getting Latest SD Card Image

Reference: https://rocketboards.org/foswiki/Documentation/AtlasSoCSdCardImage

> How to get the latest Atlas SD card image

Logged as gmacario@mac-tizy

```
cd $HOME/Dropbox/Atlas
wget http://releases.rocketboards.org/release/2015.10/atlas/atlas_sdcard_v1.1.img.tgz
```

Then extract the tarball and use [Etcher](https://etcher.io/) to burn the `atlas_sdcard_v1.1.img` file to a Micro SD-Card.

(2018-05-06 17:00 CEST)

Checking original 4 GB MicroSD Card provided with the Atlas-SoC Kit

```
root@atlas_sockit:~# cat /proc/version
Linux version 4.0.0-altera (dwesterg@sj-dwesterg2-ll) (gcc version 4.9.3 20141031 (prerelease) (Linaro GCC 4.9-2014.11) ) #1 SMP Mon Oct 5 07:51:48 PDT 2015
root@atlas_sockit:~# 
```

(2018-05-06 17:30 CEST)

Checking new 16 GB MicroSD Card programmed with `atlas_sdcard_v1.1.img.tgz`

``` 
.---O---.
|       |                  .-.           o o
|   |   |-----.-----.-----.| |   .----..-----.-----.
|       |     | __  |  ---'| '--.|  .-'|     |     |
|   |   |  |  |     |---  ||  --'|  |  |  '  | | | |
'---'---'--'--'--.  |-----''----''--'  '-----'-'-'-'
                -'  |
                '---'

The Angstrom Distribution atlas_sockit ttyGS0

Angstrom v2014.12 - Kernel 4.0.0-altera

atlas_sockit login: root
root@atlas_sockit:~# cat /proc/version
Linux version 4.0.0-altera (dwesterg@sj-dwesterg2-ll) (gcc version 4.9.3 20141031 (prerelease) (Linaro GCC 4.9-2014.11) ) #1 SMP Mon Oct 5 07:51:48 PDT 2015
root@atlas_sockit:~#
```

<!-- EOF -->