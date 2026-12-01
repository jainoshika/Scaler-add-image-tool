# Scaler Bulk Image Upload

Uploading 20 screenshots for cue cards through the `public-asset` tool is time-consuming and manual, sometimes taking 3–4 minutes per image. So I built an extension to solve two pain points:

1. **Bulk upload:** Upload multiple images at once and get all their `public-asset` links together.
2. **Direct extraction:** Upload `.docx` or `.ipynb` files, automatically extract all embedded images, upload them, and generate the public-asset links.

<img width="1917" height="598" alt="image" src="https://github.com/user-attachments/assets/518e1a7f-7ac5-4f88-97ff-f221864649e8" />


## Requirements
- Chrome or Brave on desktop
- Scaler admin access to https://www.scaler.com/admin/add_files/public-asset

## Download and setup
1. In this repo, open `scaler-bulk-upload-team-v1.2.zip` and click **Download raw file**.
2. Unzip it into a folder you will keep (deleting the folder removes the extension).
3. Open `chrome://extensions` (or `brave://extensions`).
4. Turn on **Developer mode**.
5. Click **Load unpacked** and select the `scaler-bulk-upload` folder (inside scaler-bulk-upload-team-v1.2.zip, the one containing `manifest.json`).

## Use
1. Open the `public-asset` page - https://www.scaler.com/admin/add_files/public-asset and refresh it.
2. Click **Bulk upload** (top right).
3. Drop screenshots, `.ipynb` or `.docx` files.
4. Check the order (use ↑ ↓ or ✕), then click **Upload**.
5. Click **Copy links** and paste them into your cue cards.

## Notes
- Images are added in same order as in the uploaded file.
- Uploaded links are public assets. Do not upload sensitive screenshots.
- Copy your links before refreshing the page, or they are lost.
- Linked (not embedded) images are skipped and listed as warnings.
- A `NOT UPLOADED` line means that image failed. Click **Retry failed**, then copy again.

## Update
Replace the files in your folder with the new version, click reload on the extensions page, then refresh the Scaler page.

## Problems
If the button is missing, refresh the page and check the extension is enabled. For feedbacks or issues, mail me at oshika.jain@scaler.com or DM on slack.
