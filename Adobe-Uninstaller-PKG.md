This page will detail the bash script that is included in the Adobe Uninstaller PKG.

## Adobe Uninstaller Script

Here is the bash script to uninstall Adobe apps:

```bash
#!/bin/bash
# Navigate to the Shared folder
cd /Users/Shared
# Run the Adobe Uninstaller with sudo to remove all Adobe apps
sudo ./AdobeUninstaller --all
# Delete the Adobe Uninstaller file after use
sudo rm ./AdobeUninstaller