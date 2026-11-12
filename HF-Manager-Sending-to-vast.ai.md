# Sending models to vast.ai

Since version 1.2.0 the Huggingface Manager sends models, single files and whole repos from Hugging Face straight
to a vast.ai instance you rented. You pick what to send and where it goes; **the instance downloads the files
itself**, at its own datacenter speed. Nothing passes through your computer, and the transfer keeps going on the
instance if you close the app or your internet drops.

## 1. Attach your instance

Open **vast.ai** in the top bar.

- **With a vast.ai API key** (the easy way): if you once ran `vastai set api-key <key>`, the app already finds that
  key. Otherwise open **vast.ai API key and ssh key**, paste a key from
  [cloud.vast.ai/manage-keys](https://cloud.vast.ai/manage-keys/) and click **Save**. Your instances appear in a
  list; click **Attach** on a running one. The app tries the instance's direct ssh port first, then vast's ssh proxy.
- **Without an API key:** open **Connect with an ssh command instead**, paste the command from the instance's
  *Connect* button on vast.ai (`ssh -p 12345 root@ssh4.vast.ai -L 8080:localhost:8080`) and click **Connect**. This
  also works for any other Linux machine you reach with ssh.

Your ssh key must be in your vast.ai account (*Keys*) **before** you rent the instance; for an instance rented
earlier, add the key to that instance on vast.ai. If you use a key that is not one of ssh's defaults
(`~/.ssh/id_ed25519`, `~/.ssh/id_rsa`), enter its file under **ssh private key file**.

The attached instance stays attached until you click **Detach**, also after a restart of the app. **Test** checks it
answers and shows its GPU and free disk space; **Browse files** looks around its folders.

## 2. Pick what to send

Any of these, from your own account, an organization's, or anyone else's public repos:

| Where | How |
| --- | --- |
| **My Hub** | Tick repos in the table (type another username under *Namespace* to see theirs), then **To vast.ai**. Each row's **⋮** menu has *Send to vast.ai* too. Sends whole repos. |
| **A repo's files** | Tick files and folders, then **To vast.ai**. With nothing ticked it sends the folder you are in, or the whole repo at the top. |
| **vast.ai page, paste box** | Paste one per line: `user/model`, a huggingface.co link to a repo, a folder (`.../tree/main/vae`) or a single file (`.../blob/main/model.safetensors`), `datasets/user/name`, or an `hf://` path. Click **Add**. |
| **vast.ai page, search** | Search models or datasets by name; **+** adds the whole repo, the folder button opens it so you can pick single files. |

**To vast.ai ▸ Add to the vast.ai transfer list** collects things from several repos; the **Transfer list** on the
vast.ai page sends them all in one go.

## 3. Choose where and how

The **Send to vast.ai** dialog shows how many files and how many GB you are about to send, and the free space at the
destination.

**Where on the instance**: type a path, click **Browse...** to pick a folder on the instance (**New folder** names
one that is created when the files arrive), or click a suggestion. The app suggests the instance's ComfyUI model
folders (`checkpoints`, `diffusion_models`, `loras`, `text_encoders`, `vae`...), RulZ Trainer's `models` folder,
`/workspace`, your home folder and the last places you sent to.

**How**:

| Layout | Result for `vae/diffusion_pytorch_model.safetensors` sent to `/workspace/models` |
| --- | --- |
| Keep the repo's folders | `/workspace/models/vae/diffusion_pytorch_model.safetensors` |
| Files only, no folders | `/workspace/models/diffusion_pytorch_model.safetensors`. Best for ComfyUI model folders; chosen for you when you click one. The dialog warns when two files would get the same name. |
| In a new folder named after the repo | `/workspace/models/<repo name>/vae/diffusion_pytorch_model.safetensors` |
| Into the Hugging Face cache | The `hub` cache under the instance's `HF_HOME` (the app fills it in, e.g. `/workspace/.hf_home`), where `from_pretrained()` and RulZ Trainer find the model without downloading it again. Not for buckets. |

When you tick a folder, its name is kept (sending `transformer/` keeps `transformer/...`); a single file arrives
on its own.

**Only some files** (optional): *Only files matching* `*.safetensors, *.json` and *Skip files matching*
`*.bin, *.pt, onnx/*`. Patterns match the file name or its path in the repo. Handy for repos that ship the same
weights in several formats.

Click **Send**.

## 4. Watch it

The transfer shows in the **Activity** panel with a progress bar, size and speed, and under **Transfers on the
instance** on the vast.ai page. There:

- **Cancel** stops it. Files that already arrived stay.
- **Retry** starts it again after an error or a cancel; files already there are skipped.
- **Follow** shows a running transfer in the Activity panel again, for example after you restarted the app.
- The bin button removes a finished transfer from the list (and its leftover half-downloaded files); the files that
  arrived stay.

Sending the same thing again only fetches what is missing: a file already at the destination with the same size is
skipped.

## Good to know

- **Private and gated repos** work: the app hands your Hugging Face token to the transfer over ssh. It lives only in
  the environment of the transfer process on the instance, never on a command line and never in a file there. For
  a gated model (Flux, Llama...) accept its terms on huggingface.co with the same account first.
- **The first transfer** on a new instance takes some seconds longer: it installs `huggingface_hub` into
  `~/.rulz-hf` on the instance (about 30 MB). The instance's own Python environments, ComfyUI's included, are not
  touched.
- **Speed:** a vast.ai instance typically pulls from Hugging Face at hundreds of MB/s to over 2 GB/s, much faster
  than uploading from home. Some hosts charge for download traffic: the rate is in the instance's details on vast.ai.
- **Disk space:** the dialog warns when the files don't fit. vast.ai disks cannot grow after renting.
- Leftovers of a cancelled or failed transfer sit in a hidden `.rulz-hf-partial-...` folder inside the destination
  until you Retry or remove the transfer from the list.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "refused your ssh key" | Add your public key (`~/.ssh/id_ed25519.pub` or `id_rsa.pub`) under *Keys* on cloud.vast.ai. An instance rented before that needs the key added to the instance itself (its key button on vast.ai). |
| "Could not connect" | The instance may still be starting, or stopped. Click refresh, then **Attach** again: it looks up the instance's current address. If the proxy route fails, the direct one often works (and the other way round). |
| "vast.ai refused the API key" | Make a new key at cloud.vast.ai/manage-keys and paste it under *vast.ai API key and ssh key*. |
| "No ssh program found" | Windows: *Settings ▸ System ▸ Optional features ▸ OpenSSH Client*. Ubuntu: `sudo apt install openssh-client`. |
| A file failed with 401, 403 or "gated" | Check your token under **Settings**, and accept the model's terms on huggingface.co. Then **Retry**. |
| "Could not install huggingface_hub on the instance" | The instance has no internet access to PyPI, or no `pip`. Try another instance or template. |
