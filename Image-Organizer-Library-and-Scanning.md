# Library and Scanning

The **Library** page controls which folders RulZ watches and how it groups faces. Further down it also has the [[AI tagging and search|Image-Organizer-AI-Tagging-and-Search]] card, **Appearance** (see [[Appearance|Image-Organizer-Appearance]]) and **About**. A line under **Scan now** counts your photos, faces and people.

![Library page](images/image-organizer/library-dark.jpg)

## Folders
- **Add folder...** adds a folder and everything inside it. Adding a folder that is already covered by another one is refused; adding a parent folder absorbs its sub-folders.
- **Remove from library** stops showing a folder's photos and deletes RulZ's face tags for them. **The files on your PC are never deleted.** It runs in the background (the folder shows **Removing…**); a scan that is running stops first and carries on with your other folders afterwards.
- Double-click a folder (or select it and click **Open**) to open it in Explorer.
- Each folder shows how many photos it holds, or **folder not found** if it isn't there right now.
- Files and folders whose names start with `.` or `$` are skipped.

Your files are only ever **read**. RulZ never moves, renames, edits or deletes them.

## When scanning happens

Every time the app starts, when you add a folder, and when you press **Scan now** (F5). Each scan notices new and edited photos and other changes on disk.

<details>
<summary>More details</summary>

- Automatically every time the app starts.
- When you add a folder.
- When you click **Scan now** (or press `F5`), for example after copying in new photos.

Each scan notices:

| Change on disk | What RulZ does |
| --- | --- |
| New photo | Detects its faces, adds it to the timeline |
| Edited photo (including a rating or tags another program writes into the file) | Finds its faces again. Your corrections move over to the same faces found in the same places: names, "not this person", "not a face" and profile photos. Faces you tagged by hand stay unless the picture was rotated, mirrored or cropped. |
| Only the file date changed (a backup or copy tool, a clock change on a memory card) | Nothing: the picture is the same, so its faces and tags stay as they are. (BMP and TIFF files are analyzed again to be safe, keeping your corrections as for an edited photo.) |
| Deleted photo | Removes it from the library |
| Moved or renamed photo (inside the same library folder) | Recognizes it as the same photo and **keeps its face tags**, duplicate copies included. A photo moved to a different library folder counts as deleted and new. |
| Folder missing (drive unplugged) | Leaves everything as it is until the folder is back |
| Folder or file that can't be read right now (access denied, network drop) | Keeps its photos and tags, and looks again on the next scan |
| Photo that can't be opened while it is analyzed (the drive or share went away mid-scan) | Stays waiting and is tried again on the next scan; the scan's closing message says how many are waiting |

Scanning runs in the background and you can **Pause** it (the button shows while a scan runs). A paused or interrupted scan continues where it left off next time.

</details>

## What is analyzed for each photo
1. A thumbnail is saved to speed up browsing.
2. Faces are found and each gets a numeric "fingerprint" used to group the same person.
3. For each face: expression, head direction and, when enough of the body is visible, body pose ([[How It Works|Image-Organizer-How-It-Works]]).
4. Photos are dated from the camera's EXIF date taken, or the file date if there is none.

## Face grouping sensitivity
This slider sets how similar two faces must be to count as the same person. It goes from 0.30 (**Looser**) to 0.55 (**Stricter**); the default is 0.40, and the value is shown under the slider as **Match threshold**.

- Different people end up in one group: move towards **Stricter**.
- One person is split into many groups: move towards **Looser**.

The new setting is saved straight away and used whenever faces are grouped from then on, for example during the next scan. Click **Apply and regroup** to rebuild the **unnamed** groups with it now (it is greyed out while a scan runs). Named people and all of your manual corrections are kept. **Reset to default** puts the slider back to 0.40.

## Where your data lives
`%LOCALAPPDATA%\RulZ Image Organizer` holds the library database (`library.db`), thumbnails, face crops, your preferences (`settings.ini`) and, if you use AI tagging, `ai_settings.json` and `ai.log` (see [[AI tagging and search|Image-Organizer-AI-Tagging-and-Search]]). The **About** box at the bottom of the Library page shows the app's version and this folder, with an **Open** button for it. To start completely fresh, close the app and delete that folder. Your photos are not affected.

Advanced: set the environment variable `RULZ_DATA_DIR` to keep the data somewhere else.
