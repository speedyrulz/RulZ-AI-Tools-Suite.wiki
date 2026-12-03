# Results and Past Searches

## While it runs

Counters show how many pictures were found, downloaded, checked and saved, with **Pause**, **Resume** and **Cancel**. Pictures or pages that fail are listed under **Problems**.

<details>
<summary>More details</summary>

**3. Progress** shows counters (**images found**, **downloaded**, **checked by model**, **from cache** for pictures
answered from memory, and **matches saved**; for websites also **pages crawled** and **pages queued**; a folder
search says **image files**, **read** and **unreadable files** instead), the page or file it's on, and **Pause**, **Resume** and
**Cancel**. Extra counters (full-size originals, below min size, too small, duplicates, download errors, model or
save errors, pages failed, pages skipped) appear once they're above zero. Pictures that couldn't be downloaded or
read, and pages that failed, are listed under **Problems** as they happen (click it to open the list; the newest 100
are kept); they don't stop the search ([what they mean](Image-Crawler-Troubleshooting#messages-under-problems)).

![A finished website search: the counters, one entry under Problems, and the first matches](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/rulz-image-crawler/screenshots/05-website-run.png)

The settings above are locked while a search runs. When it finishes, click **New search** to unlock them. If you
reload the page or close and reopen it, a search that is still running comes back with its counters, matches and
buttons.

If the disk the matches are saved to fills up, the search pauses with a message (the match it was saving is kept).
Free some space and click **Resume**.

</details>

## Matches

![Progress and matches in light mode](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/rulz-image-crawler/screenshots/03-light-mode.png)

Each match appears as soon as the model has checked it. It shows the picture, **how confident** the model is, a short reason, its size, where it came from, and a
**Download** link. Website matches also have a **Source page** link to the page the picture was on. Click a picture
to open it full size.

- Drag the **Show confidence** slider to the right to hide the less certain matches. It starts at the search's
  **Save if confidence ≥** value.
- **Download shown as zip** downloads the matches you can currently see, in one zip file, with the search's
  `matches.json` (which lists every match of the search, including hidden ones).
  The download starts at once: the zip is put together while it downloads, so your browser may not show its total
  size.

## Where the files are

Every search gets its own folder inside the app's `output` folder, named after the date, the site or folder, and
the tag name. The **Saved to:** line above the pictures shows the exact folder. It holds the pictures plus a
`matches.json` file that lists every match with its confidence and where it came from.

Folder searches **copy** the matching pictures there; the folder you scanned is never changed.

## Past searches

The **Past searches** list at the bottom has every earlier search, including ones from before the app was restarted.
Click **View** to see its matches again, and **Refresh** to update the list. While you look at a past search,
**Back to current search** returns to the search you started last.

A search marked **Interrupted** was still running when the app was closed. The matches it saved are kept, and
running it again with the same checklist is quick because the pictures it already checked are remembered.
