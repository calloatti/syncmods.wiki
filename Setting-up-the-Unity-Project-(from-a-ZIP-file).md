Follow these steps exactly to ensure Unity Hub recognizes the downloaded files.

## Step 1: Download the Repository
1. Go to the official **[mechanistry/timberborn-modding GitHub repository](https://github.com/mechanistry/timberborn-modding)**.
2. Near the top right of the file list, click the green **<> Code** button.
3. Select **Download ZIP** from the dropdown menu.
   *(Alternatively, you can click here for the **[Direct ZIP Download Link](https://github.com/mechanistry/timberborn-modding/archive/refs/heads/main.zip)**).*

![Screenshot showing the GitHub Code button dropdown with Download ZIP selected](INSERT_IMAGE_URL_HERE)

## Step 2: Extract the Files Safely
1. Locate the downloaded `.zip` file in your Downloads folder.
2. Extract the contents to a permanent location on your hard drive (e.g., `C:\Modding\TimberbornMods`).

> **⚠️ WARNING:** Do not extract this folder onto your Desktop or into your Documents folder if you use **OneDrive** or **Google Drive** syncing. Cloud-synced folders will frequently lock files and corrupt Unity projects!

## Step 3: Avoid the "Nested Folder" Trap (CRITICAL)
When Windows extracts a GitHub ZIP file, it usually creates a "wrapper" folder with the exact same name. **Unity Hub will not recognize your project if you select the wrong folder level.**

1. Open the folder you just extracted.
2. Look at the files inside. Do you immediately see folders named `Assets`, `Packages`, and `ProjectSettings`?
   * **If YES:** You are in the right place. Copy this folder's path from your address bar.
   * **If NO:** Open the next folder inside (likely named `timberborn-modding-main`). You should see `Assets` and `ProjectSettings` in here. **This inner folder is your actual Unity project.** Copy its path.

![Screenshot of Windows File Explorer showing a valid Unity project directory with Assets, Packages, and ProjectSettings folders](INSERT_IMAGE_URL_HERE)

## Step 4: Add the Project to Unity Hub
1. Open **Unity Hub**.
2. Go to the **Projects** tab.
3. Click the drop-down arrow next to the **Open** button and select **Add project from disk**.
4. Navigate to the folder path you found in Step 3. 
5. Click once on the folder containing `ProjectSettings` to highlight it, and click **Add Project**.

## Step 5: Add the Launch Argument
Before opening the project, you must tell Unity not to attempt to upgrade or modify Timberborn's pre-compiled game code.

1. In Unity Hub, find your newly added project in the list.
2. Click the **three dots** on the right side of the project row and select **Properties** (or "Add command line arguments").
3. In the text box, paste the following exactly:
   `-disable-assembly-updater`
4. Click **Apply** or **Save**.

## Step 6: Open and Import
1. Click the project in Unity Hub to open it.
2. A popup will likely appear warning you about compiler errors and asking if you want to enter **Safe Mode**. Click **Ignore** (or "Exit Safe Mode").
3. Once the Unity editor loads, a custom prompt will ask you to locate your Timberborn game installation (e.g., `C:\Program Files (x86)\Steam\steamapps\common\Timberborn`).
4. Select the game folder and let the import process finish.