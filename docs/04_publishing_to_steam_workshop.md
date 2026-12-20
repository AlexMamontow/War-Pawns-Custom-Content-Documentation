# Publish or update a Steam Workshop item

## Test the local copy

Open **Workshop → Mods → Open folder** to find the editable files. Edit your own local copy. Steam can replace changes made directly in a subscribed item when it updates.

Reopen **Workshop → Mods** and select your mod. Review any warnings and fix validation errors. Then launch a new game from **Workshop → Scenarios** or **Workshop → Campaigns**. These lists include local and subscribed content. Check the [publishing checklist](PUBLISHING_CHECKLIST.md) before sharing.

## Preview and visibility

`manifest.preview` is a path relative to the mod root. The same image is used for the in-game mod preview and uploaded as the Steam Workshop item preview. Popup thumbnails are separate images referenced by popup pages.

The game sets Workshop visibility to Private on both publication and update. After each successful upload, open the item in Steam Workshop and set the desired visibility before sharing it.

## Publish a new item

1. Give the mod unique IDs. Check its title, author, description and preview.
2. In `manifest.json`, leave `workshopId` empty for the first upload.
3. Select the local copy in **Workshop → Mods** and press **Publish**.
4. After a successful upload, back up the local folder. Its manifest now contains the Workshop item ID.

## Update the same item

Edit the local files, test again and keep the existing `workshopId`. Verify that it belongs to your item before pressing **Update**. Keep campaign and mission IDs stable so existing progress still refers to the same missions.

If you copied another project to start a separate mod, clear the copied Workshop ID before publishing. [Troubleshooting](TROUBLESHOOTING.md)
