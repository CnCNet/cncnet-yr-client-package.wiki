# CnCNet YR Client – Build & Package Workflow

This guide outlines the steps for updating, building, and packaging the `xna-cncnet-client` release for Red Alert 2: Yuri’s Revenge.

## Steps

1. **Clone the repository (if not already cloned):**
   ```bash
   git clone git@github.com:CnCNet/xna-cncnet-client.git
   cd xna-cncnet-client
   ```

2. **Pull the latest `develop` branch or checkout a specific release commit:**
   ```bash
   git checkout develop
   git pull origin develop
   # OR: git checkout <commit-hash>
   ```

3. **Switch to `yr/develop` branch:**
   - If it doesn't exist locally:
     ```bash
     git checkout -b yr/develop origin/yr/develop
     ```
   - If it already exists locally:
     ```bash
     git checkout yr/develop
     git pull origin yr/develop
     ```

4. **Merge changes from `develop`:**
   ```bash
   git merge develop
   ```

5. **Update the release version and Git hash:**
   - Edit: `MainMenu/MainMenuForm.cs`
   - Example commit: [ee5eda](https://github.com/CnCNet/xna-cncnet-client/commit/ee5eda426103c3befa6ce14665b3ce285181383f)


6. **Run the client in Visual Studio to ensure it compiles and launches correctly.**
    - Commit the change and latest merged files to the `yr/develop` branch once complete.

7. **Build the client using the build script:**
   - Go to the `scripts` folder
   - Double-click `Build.bat`

8. **Copy the compiled output:**
   - Find the compiled files in:  
     `Compiled/YR/Resources/`
   - Copy **all** files from there.

9. **Paste files into the package repository:**
   - Go to your local `cncnet-yr-client-package` repo.
   - Paste into:  
     `package/Resources/`  
   - You **must** get a prompt to replace files. If not, you're in the wrong directory.

10. **Run the packaged client to test:**
    - Launch: `CnCNetYRLauncher.exe`
    - Verify the version hash and client version in the online lobby.
    - Does it weerrk?

11. **Push changes:**
    - Create a new branch and push for review  
      _or_  
    - Push directly to `develop` if you're feeling like a cocky bastard.