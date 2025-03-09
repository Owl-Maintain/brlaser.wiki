# Welcome to the Owl-Maintain/brlaser Wiki!

## About `brlaser`

The `brlaser` driver is an open‐source project originally written and developed by @pdewacht. The initial commit was made on December 27, 2013, and the code was released under the *GNU General Public License* with the notice “*Copyright © 2013 Peter De Wachter*”.

The first officially supported printer was the Brother DCP-7030, which at that time had poor open‐source driver support. Using Ghostscript’s hl1250 driver, the printer only partially worked and suffered from glitches with certain fonts, likely due to its implementation of PCL emulation. In contrast, Brother provided only non‐free drivers (many of which were x86-only) for their printers.

From the beginning, `brlaser` was designed to closely mimic Brother's proprietary `rawtobr3` driver by using the same PCL and PJL commands to communicate with the printer and by handling raster data in a similar manner. It is worth mentioning that `rawtobr3` is specifically designed for Monochrome Laser Printers and does not contain the required code to support other printer types (e.g. Color Laser or InkJet). Since `brlaser` uses standard, mostly\* well-documented protocols such as PCL and PJL, it has been known to work with some non-Brother monochrome laser printers as well.

On June 30, 2014, the second officially supported printer (Brother DCP-7065DN) was added. Although the printer was capable of duplex printing, only simplex printing was supported by the driver. Duplex functionality was introduced on May 1, 2017 by @xc-racer99, who authored and tested this feature using the DCP-7065DN. Due to a bug that resulted in missing lines when printing duplex long-edge, the duplex code in `brlaser` only uses the PLC `&l2S` command for duplex; long-edge duplex printing is achieved by rotating the page 180° through a CUPS configuration in `brlaser.drv`. This approach contrasts with official Brother drivers, which use the expected PLC commands: `&l2S` for short-edge duplex, and `&l1S` for long-edge duplex (the latter is not used in `brlaser`).

## The `Owl-Maintain` Fork

While the original `pdewacht/brlaser` project has not been officially abandoned, there has been little to no activity since May 31, 2021\*\*. While @pdewacht briefly returned on February 20, 2023\*\*\*, the issue tracker has remained unmaintained.

In response to the lack of activity, @QORTEC opened a pull request to add new printer definitions for models that were reported as working in the issue tracker. This eventually led to the creation of the `Owl-Maintain` organization, as package managers began favoring the fork over the original repository.

Currently, `Owl-Maintain` is mainly focused on keeping printer definitions up to date with new entries. To avoid introducing errors or instability, `Owl-Maintain` currently restricts its code modifications to simple code changes. This policy is influenced by the primary maintainer’s (@QORTEC) self-described "limited" C++ skills. This approach will likely continue until a qualified maintainer steps forward.

---

\*      Although both PCL and PJL are generally well documented, there are vendor-specific commands that don't have any known public documentation. An example would be the PCL commands `\033*b1030m` and `1030M`; these undocumented commands are used in both the official Brother drivers and in `brlaser`’s `job.cc`.

\*\*    commits on May 31, 2021: Introduced GitHub Actions

\*\*\*  commits on February 20, 2023: Update GitHub actions, resolve compiler issues, and pulled a pull request correcting the MFC-7460DN PPD file name
