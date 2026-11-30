# auprint

Allows you to setup Aarhus University's printers on their `prt11.uni.au.dk` server.

For other possible ways of printing on Aarhus University's printers see https://matfystutor.dk/wiki/Printere (danish)

Requires CUPS, smbclient and python3 to work.

Additionally your user must have permissions to add printers using `lpadmin`.

Adding printer admin permissions to an user
==
If you do not have permission to add a printer using `lpadmin`, you probably just need to add your user to a specific group.

On Arch Linux this should work:

```
sudo gpasswd sys -a "$(id -un)"
```

On Ubuntu this should work:

```
sudo gpasswd lpadmin -a "$(id -un)"
```

After adding yourself to the group, you will need to logout and login again to make the changes take effect.

macOS
==
CUPS and python3 are already included with macOS. To get `smbclient`, install samba using [Homebrew](https://brew.sh):

```
brew install samba
```

On macOS, auprint uses the bundled `Generic-PDF_Printer-PDF-macOS.ppd` as the generic PPD file, so keep it in the same directory as the `auprint` script.


TODO
==

- Use pycups instead of using cups CLI for doing stuff
- Maybe use https://munki.au.dk/public/printer_info.plist instead of `smbclient` for listing printers
