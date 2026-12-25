# Reel Diary for Windows 8

## Upload to GitHub
1. Create a new public repository called `reel-diary`.
2. Upload `index.html`, `main.js`, `package.json` and `README.md`.
3. Create `.github/workflows/build.yml`: click **Add file**, then **Create new file**, type `.github/workflows/build.yml` as the name, and paste the contents of the file in this folder.
4. Click **Commit changes**.

## Get the Windows app
1. Open the **Actions** tab of the repository.
2. Open the latest run named "Build Windows app" and wait for the green tick (about 5 minutes).
3. Under **Artifacts**, download `Reel-Diary-Windows` and unzip it.

## Install on the laptop
1. Check your Windows type: right-click **Computer**, choose **Properties**, and read "System type".
   - 64-bit: run `Reel Diary-x64.exe`
   - 32-bit: run `Reel Diary-ia32.exe`
2. Double-click the file. It runs without installing.
3. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the app is not signed by a paid certificate.
4. Open **Settings** in the app's menu, paste your TMDB API key, and click **Save**.

Search and movie data need an internet connection. Your wallet is saved on the laptop.
