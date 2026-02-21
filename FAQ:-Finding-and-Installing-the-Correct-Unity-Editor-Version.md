### Q: How do I know which version of the Unity Editor to install for a game?
**A:** You can find the exact version the game was built with by checking its `Player.log` file. 

For example, if you are looking for the version used by Timberborn on Windows:
1. Open your file explorer and navigate to: `C:\Users\[YourUsername]\AppData\LocalLow\Mechanistry\Timberborn\Player.log` *(Note: Replace `[YourUsername]` with your actual Windows username)*.
2. Open the `Player.log` file in a text editor like Notepad.
3. Search for the line that starts with: 
   > `Initialize engine version:`
4. The number that follows (e.g., `6000.3.6f1 (bbb010bdb8a3)`) indicates that `6000.3.6f1` is the exact Unity Editor version you need.

Or, check this link: https://github.com/mechanistry/timberborn-modding/blob/main/ProjectSettings/ProjectVersion.txt

---

### Q: Where do I download that specific version of Unity?
**A:** You can find both current and older versions in the official Unity Release Archive.

1. Go to the [Unity Release Archive](https://unity.com/releases/editor/archive).
2. Scroll through or search the page for the exact version number you got from the log file (e.g., `6000.3.6f1`).
3. Click the **Unity Hub** install button next to that version.
4. This will automatically open Unity Hub on your PC and prompt you to begin the installation process.