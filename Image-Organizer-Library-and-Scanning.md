# Library and Scanning

The **Library** page controls which folders RulZ watches and how it groups faces.

![Library page](images/image-organizer/library-dark.jpg)

## Folders
- **Add folder...** adds a folder and everything inside it. Adding a folder that is already covered by another one is refused; adding a parent folder absorbs its sub-folders.
- **Remove from library** stops showing a folder's photos and deletes RulZ's face tags for them. **The files on your PC are never deleted.**
- Double-click a folder (or select it and click **Open**) to open it in Explorer.
- Each folder shows how many photos it holds, or **folder not found** if it isn't there right now.
- Files and folders whose names start with `.` or `$` are skipped.

Your files are only ever **read**. RulZ never moves, renames, edits or deletes them.

## When scanning happens
- Automatically every time the app starts.
- When you add a folder.
- When you click **Scan now** (or press `F5`), for example after copying in new photos.

Each scan notices:

| Change on disk | What RulZ does |
| --- | --- |
| New photo | Detects its faces, adds it to the timeline |
| Edited photo | Finds its faces again from scratch. Corrections you made to the faces in that photo (and faces you tagged by hand) are not kept, though its faces can still join the right people automatically. |
| Deleted photo | Removes it from the library |
| Moved or renamed photo (inside the same library folder) | Recognizes it as the same photo and **keeps its face tags**. A photo moved to a different library folder counts as deleted and new. |
| Folder missing (drive unplugged) | Leaves everything as it is until the folder is back |

Scanning runs in the background and you can **Pause** it (the button shows while a scan runs). A paused or interrupted scan continues where it left off next time.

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
`%LOCALAPPDATA%\RulZ Image Organizer` holds the library database, thumbnails, face crops and your preferences (`settings.ini`). The **About** box at the bottom of the Library page shows the app's version and this folder, with an **Open** button for it. To start completely fresh, close the app and delete that folder. Your photos are not affected.

Advanced: set the environment variable `RULZ_DATA_DIR` to keep the data somewhere else.
