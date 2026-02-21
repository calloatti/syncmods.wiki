## FAQ: Using an Existing Visual Studio Installation with Unity

### Q: Do I need to reinstall Visual Studio through Unity Hub if I already have it?
**A:** No, you don't. When Unity Hub prompts you to select modules during a new editor installation, simply uncheck the **Microsoft Visual Studio Community** box to skip the redundant installation.

---

### Q: Do I need to change anything in my existing Visual Studio setup?
**A:** Yes, your existing installation needs the specific tools required to understand Unity's code. 

1. Open the **Visual Studio Installer** app on your PC.
2. Click **Modify** next to your currently installed version.
3. Scroll down to the **Gaming** section.
4. Check the box for **Game development with Unity**.
5. Click **Modify** in the bottom corner to apply the update.

---

### Q: How do I connect my existing Visual Studio to Unity?
**A:** You need to tell Unity to use your installed version as its default script editor.

1. Open your Unity project.
2. Go to **Edit > Preferences** (Windows) or **Unity > Settings** (Mac).
3. Select the **External Tools** tab on the left sidebar.
4. Change the **External Script Editor** dropdown to your specific version of Visual Studio.