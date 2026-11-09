# Cloud and remote

## vast.ai

The repo is public, so a vast.ai template only has to point at it. Everything is in `scripts/vast/`.

1. Install the CLI and log in: `pip install vastai`, then `vastai set api-key <your key>`.
2. Create the template once with `bash scripts/vast/create_template.sh`, or in the web editor with the settings in the
   README's *Running on vast.ai* section (image `vastai/pytorch:cuda-12.8.1-auto`, ports 1111 / 7870 / 8080 / 22, the
   provisioning script URL, 120 GB of disk).
3. Rent a GPU from the template. The instance installs RulzTrainer and starts the WebUI; open it from the instance's
   *RulzTrainer* link.
4. Upload your dataset on the **Dataset** tab (uploads go to the instance), train, and download the LoRA.

Models download from Hugging Face on the first run; none of Comfy-Org's single-file repos needs a token. A token
(`HF_TOKEN`, in your vast.ai account's environment variables) is needed for gated repos: FLUX 3 Klein's and FLUX.2
Klein 9B's diffusion models (Black Forest Labs' own repos; accept the license on the model page first), SAM 3, or the
original MOSS-Image repos.

## Work on an instance from your own computer

`scripts/vast/rulz_remote.py` reaches the RulzTrainer on an instance over ssh: its runs, logs and likeness probes,
starting and stopping runs, and fetching their files. It is made for an AI assistant with a shell as much as for you:
tell Claude Code that an instance is up and ask it to run a test, and it can start the run, watch it and read the probes
itself.

You need the `vastai` CLI with your API key, and an ssh key added to your vast.ai account (*Account*, *SSH Keys*). Nothing
is installed on the instance, and one that is already running works as it is.

```bash
python scripts/vast/rulz_remote.py connect                  # find the instance, test ssh, show its state
python scripts/vast/rulz_remote.py jobs                     # every run: step, loss, best probe
python scripts/vast/rulz_remote.py log my_lora -n 200       # train.log; --console for tracebacks, --grep REGEX
python scripts/vast/rulz_remote.py probes my_lora --last 5  # the likeness scores of the last probes
python scripts/vast/rulz_remote.py pull my_lora --what logs --what probes   # to ~/.rulz_vast/runs/<instance>
python scripts/vast/rulz_remote.py start --job test1 --from my_lora --set steps=300 --dry-run
python scripts/vast/rulz_remote.py wait test1               # blocks until the run ends
```

- `start` puts the run in the WebUI's queue, so it shows on the **Monitor** like one you queued yourself, waits its turn
  behind a running job, and *Stop* on the page stops it. `--dry-run` shows what would change and queues nothing. With or without it, the settings get the trainer's full check first, so what training would refuse is refused here. `--config FILE` starts from a local config of any size.
- `sync` copies your own checkout's code to the instance, to test a change before a release.
- `push PATH datasets` copies a dataset up. Its hidden files and folders stay behind (v2.46.0), including its
  `.rulz_cache` of prepared latents, which can be gigabytes and which the instance makes for itself; `--with-cache`
  sends them too.
- `connect --wait 600` waits for an instance that is still installing. `connect --attach-key` adds your ssh key to an
  instance you rented before you added the key to your account.

Reading changes nothing on the instance. The tool never rents, stops or destroys an instance, so one you leave running
keeps billing, and its disk goes with it when you destroy it: `pull` what you want to keep first. The README's *Running
on vast.ai* section lists every command.

## From your phone or another computer (Tailscale)

Start the WebUI with Tailscale: double-click `run_webui_tailscale.bat` on Windows, or `./run_webui.sh 7870 127.0.0.1
tailscale` on Linux. It runs `tailscale serve`, so the WebUI stays on `127.0.0.1` and Tailscale publishes it over HTTPS at
`https://<machine>.<tailnet>.ts.net:7870`. Only devices logged in to your tailnet can open it. You need Tailscale
installed and logged in, and HTTPS certificates turned on for the tailnet.

Remote browsers get no native *Browse* buttons (those dialogs would open on the training machine's screen): type paths,
or use the in-page file browser and the dataset upload.

## A job keeps running without the page

Training is its own process. Closing the tab, opening the WebUI from another device or restarting the WebUI does not stop
it; the page reconnects to the running job and opens on the Monitor. Its *Log and saved files* section downloads any
LoRA the run has saved (pick it in the dropdown), all of them as one zip, the logs and settings as a zip, or every
probe or sample image as a zip, so the files
come straight to the computer you are browsing from. **Previous Runs** offers the same downloads for earlier runs.
