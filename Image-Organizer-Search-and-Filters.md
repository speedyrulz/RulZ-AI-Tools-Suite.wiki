# Search and Filters

The search box on the **Photos** page understands people, expressions, head direction and body pose. Type, or click the **Filters** chips.

![Search box and filters](images/image-organizer/search-filters.jpg)

## The Photos page
- Every photo, newest first, grouped by month (by the camera's date taken, or the file date if there is none).
- `Ctrl` + mouse wheel makes the tiles bigger or smaller.
- Click a photo to open it in the [[Photo Viewer|Image-Organizer-Photo-Viewer]]. Right-click it for **Open**, **Show in folder**, **Open with default app**, **Copy path**, **Look for something in this photo...** and **Tag with AI...** (the last two are explained in [[AI tagging and search|Image-Organizer-AI-Tagging-and-Search]]).
- Select several (tick the circle on a tile, `Ctrl`+click, `Shift`+click for a range, or `Ctrl+A`) and a bar offers **Show in folder**, **Copy paths** (one file path per line), **Look for...** and **Tag with AI**. `Esc` clears the selection.
- The **AI** button next to **Filters** opens a menu: **Look for something...**, **Tag photos with AI...** and **AI settings...** (which jumps to the AI card on the Library page).

## How the search box works

Words in one group describe one person (`Peggy smiling`); separate people with a comma (`Mom, Dad`).

<details>
<summary>More details</summary>

- **Words in the same group describe one person.** `Peggy Whitson smiling` means *Peggy, and she is smiling*.
- **Separate groups with a comma** (or `and`, `+`, `&`, `;`). `Mom, Dad` means photos with both.
- Names can be partial: `pegg` finds Peggy Whitson. As you type, matching names are suggested.
- Leave out the name to mean anyone: `smiling` finds photos where anybody smiles.
- Only names you gave on the People page are searched (hidden people included). If no one has that name, the page says so.
- A group that is exactly someone's name always means that person, even if the name is also a search word (someone you named `Happy`).
- With [[AI tagging and search|Image-Organizer-AI-Tagging-and-Search]] set up, other words (`red sweater`, `car`) also find AI tags and Look for results.
- Forgot the commas? `mom dad smiling` still works when each word matches a name: it is read as `mom smiling, dad smiling`.

| You type | You get |
| --- | --- |
| `Mom` | Photos of Mom |
| `Mom, Dad` | Photos with Mom and Dad |
| `smiling` | Photos where anyone is smiling |
| `Mom smiling, Dad` | Mom smiling, with Dad somewhere in the photo |
| `Dad facing left` | Dad's head turned toward the left side of the photo |
| `standing` | Anyone standing |
| `Mom sitting, Dad standing` | Mom seated and Dad standing in the same photo |

![Searching a name and an expression](images/image-organizer/search-text.jpg)

</details>

## Expression
`smiling` (also happy, grinning), `neutral` (serious), `not smiling`, `surprised`, `sad`, `angry`, `disgusted`, `scared`, `smirking`.

## Head direction
`facing camera` (also facing forward), `facing left`, `facing right`, `looking up`, `looking down`, `side profile`, `head tilted`.

"Left" and "right" are as you see them in the photo.

## Body pose
`standing`, `sitting` (seated), `lying down`, `arms raised` (hands up).

## Filters
Click **Filters** to show a row of chips for each group. Click a chip to turn it on, click it again to turn it off. One chip per row is active at a time, and the button shows how many filters are on. Chips apply to the people in your search box, or to **anyone** if the box is empty. **Clear filters** resets them.

| Row | Chips |
| --- | --- |
| Expression | Smiling, Neutral, Surprised, Sad, Angry, Scared |
| Direction | Facing camera, Facing left, Facing right, Looking up, Looking down, Side profile, Head tilted |
| Pose | Standing, Sitting, Lying down, Arms raised |

`disgusted`, `smirking` and `not smiling` have no chip; type them in the search box.

## How accurate is it?
Expression, direction and pose are **estimated by the computer** and will not always be right.

- A smirk may be read as a smile, and some faces read "neutral" when you'd call them a slight smile.
- Left and right are fairly reliable; up and down are less so.
- **Standing and sitting need the person's legs (an ankle) in the photo.** Head-and-shoulders and waist-up shots get no standing or sitting; **lying down** and **arms raised** only need the upper body (shoulders and hips). A person is only covered if their face was found, and in photos with many faces only the 12 largest get a pose. People floating in weightlessness or leaning on furniture can confuse it.
- In crowded group photos where bodies overlap, a pose can be wrong.

If a search misses something, try fewer words or a chip. You can always see what RulZ decided for a face in the [[Photo Viewer|Image-Organizer-Photo-Viewer]].
