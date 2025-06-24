Build & Package Workflow

This guide outlines the steps for updating, building, and packaging the `xna-cncnet-client` release for Red Alert 2: Yuri’s Revenge and publishing a new version of the client for players.

## Updating the XNA CnCNet Client binaries for the package

1. **Download the latest client binaries release:**
   - Find the latest released client from [XNA CnCNet Client repo releases page](https://github.com/CnCNet/xna-cncnet-client/releases).
   - Download the `[xna-cncnet-client-X.Y.Z.7z]` file, inside of which the updated `Resources` folder should reside.
   - Make note of any migration steps noted in the release.

2. **Clean up old binaries folders:**
   - Go to your local `cncnet-yr-client-package` repo.
   - Go to
     `package/Resources/`
   - Delete `Binaries` and `BinariesNET8` to ensure that no obsolete/renamed library files remain.

3. **Paste files into the package repository:**
   - Go to your local `cncnet-yr-client-package` repo.
   - Unarchive `Resources` folder from `[xna-cncnet-client-X.Y.Z.7z]` file downloaded earlier into the folder:  
     `package/`  
   - You **must** get a prompt to replace `package/Resources/` folder and files inside it. If not, you're in the wrong directory.

4. **Apply the migration steps:**
   - If updating to next version: follow the instructions from release notes mentioned in step 1.
   - If updating skipping multiple versions, either:
     - look up all release notes skipped and apply migrations;
     - or refer to the [client docs on migration](https://github.com/CnCNet/xna-cncnet-client/blob/develop/Docs/Migration.md).

5. **Run the packaged client to test:**
   - Launch: `CnCNetYRLauncher.exe` on Windows or `YRLauncherUnix.sh` on Linux/Mac.
   - Verify the version hash and client version in the online lobby.
   - Does it work? If no - you missed some migration steps or screwed up somewhere in the steps above, verify your changes or start anew.

6. **Push changes:**
   - Create a new branch and push for review.


## Updating the Yuris Revenge Package:

1. **Make new draft release on github:**
   - Go to https://github.com/CnCNet/cncnet-yr-client-package/releases and click 'Draft a New Release'

2. **Increment or choose a new tag:**
   - Choose tag: yr-8.73 just increment the version, if a hot fix increment 0.0.1, normal release increment 0.1

3. **Ensure branch is develop:**
   - Target branch should be develop. Populate title and description.

4. **Publish Release:**
   - Click 'Publish Release', this triggers Github actions to automatically create a release build on the server, 5-10mins.

5. **WinSCP:**
   - Once it's done, open Winscp or putty to connect to the "new-secure" server and go to: /home/cncnet/downloads.cncnet.org/public/updates/games/yr/updates you will see a directory created with the version you specified.

6. **WinSCP Server Steps:**
   *  At /home/cncnet/downloads.cncnet.org/public/updates/games/yr you can update the link for DEV, LIVE, the client will then use those builds
   *  To test in DEV: edit symbolic link for dev to the new version e.g. updates/8.73.0. Always best to test the update in DEV first
   *  To update live: edit symbolic link for live to the new version e.g. updates/8.73.0
   *  Copy the `CnCNet5_YR_Installer_$version.exe` from the release page to /home/cncnet/downloads.cncnet.org/public/CnCNet5_YR_Installer.exe (ensuring the file is owned by cncnet:cncnet)

7. **Client Test:**
   - Open client and download the update and make sure it downloads successfully