## This page is a work in progress - all questions will be answered soon (tm)

### How do I dump/extract my games?
The recommended method is to insert your game disk into a modded Xbox and directly transfer the files off the disc via FTP (usually in the /D/ directory) using a program such as [Filezilla](https://filezilla-project.org/) or [WinSCP](https://winscp.net/). Ensure the disc is clean and your Xbox's DVD drive is in working order.

That is the most straightforward method, though there are more methods that make more complete dumps such as using a [special drive such as one flashed with 'Kreon' firmware](http://forum.redump.org/topic/6073/xbox-1-360-dumping-instructions/). Once completed you can extract the resulting .iso using a tool such as XDVDmulleter (these are not standard .iso files - do *not* use winRAR or 7zip).

Methods such as DVD2Xbox or other similar tools are *not* recommended due to their tendency to make modifications to the Xbe file (region check/anti-piracy bypasses - this is not needed for Cxbx-Reloaded and may cause issues).

### Can't I just download games?
Downloading copies of games - even ones that you own a disc of is illegal. The Cxbx-Reloaded developers and contributors will not provide support for these pirated copies, please do not submit bug reports of them.

### How do I install and use a dashboard?

### Where are save files stored?
Save files are stored inside the Partition1 folder of Cxbx-Reloaded's Emudisk:
%appdata%\Cxbx-Reloaded\EmuDisk\Partition1\ 

### Why don't the save files from my Xbox work?
Xbox saves are encrypted and require a key from the actual console to use - unfortunately there is currently no easy way to get these keys from your Xbox.

### A game was working before, but when I updated Cxbx-Reloaded it no longer works?

### How do I run games in a higher resolution such as 720p, 1080p, or 4K?

### What are the LLE options for? Should I enable them?

### What is LTCG (Link-Time Code Generation)?

### What does 'LED' in the upper right of the window mean?
This is the light that would normally be on the front of the Xbox. Some dashboards may change it or it may flash different colors to show error codes.
