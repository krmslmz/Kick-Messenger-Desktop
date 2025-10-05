# KickMessenger Installer — Return Codes

Installer type: NSIS (Electron builder)

Return codes:
- 0  = Success (installed/updated successfully)
- 1  = Error (installation failed or aborted)
- 2  = User canceled (setup aborted by user)   [if applicable]
- 100 = Reboot required (not used by default)  [reserved, not used; installer never auto-reboots]
