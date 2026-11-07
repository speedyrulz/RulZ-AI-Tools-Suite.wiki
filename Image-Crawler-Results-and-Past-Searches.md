# Results and Past Searches

## While it runs

**3. Progress** shows counters (pictures found, checked by the model, answered from memory, matches saved; pages
too for websites), the page it's on, and **Pause**, **Resume** and **Cancel**. Pictures that couldn't be downloaded
or read are listed under **Problems** (click it to open the list); they don't stop the search
([what they mean](Image-Crawler-Troubleshooting#messages-under-problems)).

## Matches

![Progress and matches in light mode](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/rulz-image-crawler/screenshots/03-light-mode.png)

Each match appears as soon as the model has checked it. It shows the picture, **how confident** the model is, a short reason, its size, where it came from, and a
**Download** link.

- Drag the **Show confidence** slider to the right to hide the less certain matches.
- **Download shown as zip** downloads the matches you can currently see, in one zip file.

## Where the files are

Every search gets its own folder inside the app's `output` folder, named after the date, the site or folder, and
the tag name. The **Saved to:** line above the pictures shows the exact folder. It holds the pictures plus a
`matches.json` file that lists every match with its confidence and where it came from.

Folder searches **copy** the matching pictures there; the folder you scanned is never changed.

## Past searches

The **Past searches** list at the bottom has every earlier search, including ones from before the app was restarted.
Click **View** to see its matches again, and **Refresh** to update the list.
