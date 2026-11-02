# Previous runs

The **Previous Runs** tab keeps the likeness history of every run, a bit like TensorBoard, so you can lay runs over each
other and see which setup learned the likeness faster or higher, even after a later run reused the same job name.

## What is saved

Every run that has likeness scores writes one small file in `output/_history/` while it trains (a crash keeps what was
saved) and once more when it ends. It keeps what the Monitor's two likeness charts show, on the run's own normalized scale
(0 = a stranger, 100 = the references):

- **Identity similarity:** the mean face and mean body score of the sample images at each sampling step.
- **Likeness probes & controller:** the smoothed face, body and combined score at each probe.

It also keeps the run's name, start time, state, step count and the main settings (adapter, learning rate, loss and score
weights, and so on). Runs from before the history existed are imported from their job folders when the tab first opens,
or any time with **Import old runs**.

## Comparing runs

1. Tick any number of runs in the table. It lists each run's start, state, steps, adapter, learning rate, last face, body
   and combined score, and its best combined score.
2. The two charts overlay them: one colour per run, solid lines for the face, dashed for the body and thick for the
   combined score. The *Show lines (all runs)* chips above each chart (Face, Body, Combined) switch that line on or off for every ticked run at once. A race run draws each
   configuration's probe lines in its own colour, named after it; **Import old runs** adds that to races saved before
   this existed, while their job folder is still there.
3. **Rename** gives a run a name of your own, which the table and the legends use. **Remove from history** deletes its
   history file only; the job folder, its LoRA files and samples are never touched.
4. **Export spreadsheet** downloads each ticked run's likeness spreadsheet, the same file as the Monitor's: every
   probe's face, body and combined score as formulas, with the run's scale on an editable Scale sheet. It is built from
   the raw probe scores the history keeps, so it works even after a new run has reused the job folder. Runs saved
   before v2.9.0 have those scores only while their job folder still holds the run (opening the tab or **Import old
   runs** adds them then).
5. **Saved files** downloads a ticked run's LoRAs (one picked in a dropdown, or all of them as a zip) and its logs and
   settings as a zip, while its job folder still holds that run. When a later run of the same job name has reused the
   folder, the section says so instead.

A run that is still training updates on the page by itself.

**Comparing on one scale.** Runs trained with different face / body scale settings (or before a default changed) score
on different rulers. Switch on **Compare on one scale** above the likeness chart and set the face span and curve, the
body span and curve and the face weight: every ticked run and the table are rescored with those, each still from its
own step-0 floor and references. **Recommended** fills in face 1.1 / 3, body 1 / 1 and 80% face, which spreads the
face lines apart and keeps the body (which rarely differs between runs) from swinging the combined score. Runs saved
before v2.9.0 need their raw probe scores for this; a note names any that stay on their own scale.

**Comparing probe images.** Below the charts, *Probe images* shows the ticked runs' probes side by side: choose Face or
Body and a probe step, and each run (or each racer of a race) shows its images from that step in one row, with their
scores. Tick the box under any two images, from any run and any step, to open them side by side, large. A note warns
when the runs used different probe settings, since their probes are then not the same test. The images are kept with
each run, so reusing a job name does not lose them; runs from before v2.4.0 get theirs with **Import old runs** while
their job folder still holds that run.

Runs saved before the face scale was stretched (see [Character LoRAs](RulzTrainer-Character-LoRAs)) used the plain face scale, so
their face numbers read higher than a new run's for the same likeness; compare those with care.

See [Character LoRAs](RulzTrainer-Character-LoRAs) for what the scores mean.
