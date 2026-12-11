# sstv-spin
-----------

This is a P2X8C4M64P/Propeller 2 library of Slow-scan TV (SSTV) encoders.

**IMPORTANT**: This software is meant to be used with the [p2-spin-standard-library](https://github.com/avsa242/p2-spin-standard-library) (P2X8C4M64P). Please install the library first before attempting to use this code, otherwise you will be missing several files required to build the project.


## Salient Features

* Modulators:
    * Scottie-1 (320x256 images)
    * Scottie-2 (320x256 images)
    * Martin-M1 (320x256 images)


## Requirements

P2/SPIN2:
* Minimum 80MHz system clock
* p2-spin-standard-library
* [fileformats-spin](https://github.com/avsa242/fileformats-spin) for BMP image support
* Line-level audio interface to a receiver
* SSTV receiver (e.g., a PC with QSSTV)
* SD card with BMP file(s) on it
* 1 free core/cog for the signal synthesis


## Compiler Compatibility

| Processor | Language | Compiler               | Backend      | Status                |
|-----------|----------|------------------------|--------------|-----------------------|
| P2        | SPIN2    | FlexSpin (7.8.1)       | NuCode       | FTBFS                 |
| P2        | SPIN2    | FlexSpin (7.8.1)       | Native/PASM2 | OK                    |

(other versions or toolchains not listed are __not supported__, and _may or may not_ work)


## Confirmed decoder compatibility

* QSSTV
* OnAir (slant correction may not be adequate at lower P2 sysclocks)


## References

* [SSTV Scottie 1 Encoder explanation](https://radio.clubs.etsit.upm.es/blog/2019-08-10-sstv-scottie1-encoder/)
* [Formats of slow-scan TV transmission](https://www.sstv-handbook.com/download/sstv_04.pdf)


## Limitations

* BMP files must (currently) be 24 or 32bpp and (probably must) be created by an application that saves BMPs with a BITMAPV5HEADER type header

