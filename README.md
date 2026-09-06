Alarm Clock PowerPro - Professional Portable Alarm / Timer / Scheduling Software
Version: 2026.09.04

This is a portable application. No installation or administrator privileges are required.

____________________________________
SYSTEM REQUIREMENTS

Windows 10 19045.x or later (64-bit) is the supported floor.

No installation is required - fully portable.

The program is not blocked from launching on earlier builds and may run on
older Windows 10 versions, but versions earlier than 19045.x are not
supported. Dark mode will be problematic on older versions.

____________________________________
QUICK START

Run "Alarm Clock Launcher.exe" to start Alarm Clock PowerPro.

____________________________________
INSTALLATION

Alarm Clock PowerPro does not use a traditional installer.

To install:
1) Extract the official distribution ZIP.
2) Place the resulting folder wherever you want the program to reside.
3) Run "Alarm Clock Launcher.exe".

The entire program is self-contained in its folder.

____________________________________
UPDATES

TL;DR: Use the 'Update' item from the '?' menu to get a clean update + minimal old data preserved (no logs, no backup, etc).

Alarm Clock PowerPro includes a user-directed self-update system.

The self-update is NOT automatic. The program does not silently download,
install, or restart itself.

When you choose to update, the update process downloads the requested
version, unzips & stages the new installation, migrates the current user data,
backs up and replaces the active installation, and restarts the program.

The update process is designed to provide the practical benefits of a
clean program-file installation while preserving your alarms, settings,
and application state.

Only the known, expected six user-data files are migrated. Program files
from the old installation are not copied into the new installation.

This means an update does not carry forward:
- old DLLs
- obsolete or replaced program files
- log files
- temporary files
- debugging files
- old backups
- miscellaneous files left in the installation folder
- other unrecognized files

The new installation starts from the files supplied by the new release.
Only the required user data is brought forward.

The previous installation is retained as a backup until the update has
completed successfully.

If the update cannot be completed successfully, the process is designed
to leave the existing installation usable.

IMPORTANT:
The self-update is intentionally user initiated and user directed.
No update is performed merely because a new version exists.

____________________________________
WHAT USER DATA IS PRESERVED

The following files constitute the application's persistent user data:

  /Data/Alarms/Alarms.xml
  /Data/Alarms/ArchivedAlarms.xml
  /Data/Config/Config.xml
  /Data/State/State.xml
  /Data/State/State_old.xml
  /Data/License/License.lic

These files are migrated during a self-update.

Other files in the old installation are not assumed to be user data and
are not migrated automatically.

____________________________________
SAMPLE ALARMS

Sample alarms are distributed separately from the live alarm database.

Example schedules are provided as standard iCalendar (.ics) files.

This keeps example schedules separate from the user's actual Alarms.xml
database and prevents sample alarms from being treated as part of the
application's normal user data.

Users may import an .ics sample when they want to experiment with or
examine a particular schedule.

Sample files are optional and are not required for normal operation.

____________________________________
MEDIA

Alarm Clock PowerPro alarms reference media files by filename.

The official program distribution contains the media supplied with the
release. User-added or modified media is considered personal data and
is not automatically assumed to be part of the program installation.

If you have added, removed, renamed, replaced, or edited media files,
preserve those files separately before performing a manual clean install.

Using the update routine from the menu does not overwrite media.
The belief that a user can normalize volume, trim, or otherwise modify the media is held foremost.
Only new media is added during an update.

____________________________________
LICENSE

Free for personal / 3-device use.

Full License:              /LICENSE.txt
Third-Party Assets:        /NOTICE.txt

____________________________________
PORTABLE

No installation required.
No AppData.
No registry writes unless explicitly enabled.
No Visual C++ Redistributable required.

Move or copy the entire program folder to relocate the application.

____________________________________
MULTIPLE VERSIONS

Multiple versions may be stored on the same computer.

One version can run multiple data directories using the -datadir:"<directory>" command line. 
Be sure to close all copies before updating.

____________________________________
DOCUMENTATION

Features:                   /Docs/Features.txt
Version ("patch") Notes:    /Docs/Version.txt
Developer Notes:            /Docs/Dev notes.txt
Third-Party Licenses:       /NOTICE.txt
