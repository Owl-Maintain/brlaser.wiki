## Ports & Packages
`brlaser` is available on a wide range of operating systems and distributions. Users can typically find and install the driver through their system's package manager or software center by simply searching for `brlaser`. In some cases, the package may appear under a different name, such as `printer-driver-brlaser` or `brother-brlaser`. The table below provides a semi-up-to-date list of operating systems that include `brlaser` in their repositories, along with information on whether the package is built against the original upstream version by `pdewacht` or the `Owl-Maintain` fork, as well as a link to the relevant package source:

| Operating System    | Upstream     | Link                                                                                                |
|---------------------|--------------|-----------------------------------------------------------------------------------------------------|
| Alpine Linux        | Owl-Maintain | https://pkgs.alpinelinux.org/package/edge/community/x86_64/brlaser                                  |
| ALT Linux           | Owl-Maintain | https://packages.altlinux.org/en/sisyphus/binary/printer-driver-brlaser                             |
| Arch Linux          | Owl-Maintain | https://aur.archlinux.org/packages/brlaser                                                          |
| Chimera Linux       | Owl-Maintain | https://pkgs.chimera-linux.org/package/current/main/x86_64/brlaser                                  |
| Debian              | Owl-Maintain | https://tracker.debian.org/pkg/brlaser                                                              | 
| Fedora              | Owl-Maintain | https://src.fedoraproject.org/rpms/printer-driver-brlaser                                           |
| Gentoo              | Owl-Maintain | https://packages.gentoo.org/packages/net-print/brlaser                                              |
| Guix                | Owl-Maintain | https://packages.guix.gnu.org/packages/brlaser                                                      |
| OpenMandriva        | Owl-Maintain | https://github.com/OpenMandrivaAssociation/brlaser                                                  |
| openSUSE            | Owl-Maintain | https://build.opensuse.org/package/show/Printing/printer-driver-brlaser                             |
| openSUSE Tumbleweed | Owl-Maintain | https://build.opensuse.org/package/show/openSUSE:Factory/printer-driver-brlaser                     |
| NixOS               | Owl-Maintain | https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/br/brlaser                                |
| SlackBuilds         | Owl-Maintain | https://slackbuilds.org/repository/15.0/system/brlaser/                                             |
| Solus               | Owl-Maintain | https://github.com/getsolus/packages/tree/main/packages/b/brlaser                                   |
| Ubuntu              | Owl-Maintain | https://launchpad.net/ubuntu/+source/brlaser                                                        |
| Void Linux          | Owl-Maintain | https://github.com/void-linux/void-packages/tree/master/srcpkgs/brother-brlaser                     |
| FreeBSD             | Owl-Maintain | https://www.freshports.org/print/brlaser                                                            |
| NetBSD              | Owl-Maintain | https://pkgsrc.se/print/brlaser                                                                     |
| OpenBSD             | Owl-Maintain | https://openports.pl/path/print/brlaser                                                             |
| MacPorts            | pdewacht     | https://ports.macports.org/port/brlaser                                                             |

---

## Building from Source
This section is for packagers or "advanced" users who prefer to build `brlaser` from source.

Thanks to its minimal dependencies, the build process is easy and straightforward.

**Before You Build**:
1. Make sure your build environment is properly set up with the necessary tools, including CMake and a compatible C++ compiler.
2. Obtain the source code by downloading the [latest release](https://github.com/Owl-Maintain/brlaser/releases/latest) or cloning the Git repository.
3. Install the **Build Dependencies**: *CUPS Development Libraries* (Package names typically include `cups` or `libcups` and will end in either `dev` or `devel`.
   The correct package should contain the pkg-config file `/usr/lib/pkgconfig/cups.pc`.)

Now, navigate to the source directory and follow the build instructions:
```bash
cmake .
make
sudo make install
```

The last step before you can start printing is to verify that the **Runtime Dependency** is installed: `ghostscript`.

You are now ready to start printing with `brlaser`!

*Note to Packagers*:
- Please declare `ghostscript` as an explicit runtime dependency. This is essential for the proper functioning of `brlaser` and reduces user confusion if the package is missing from their system.