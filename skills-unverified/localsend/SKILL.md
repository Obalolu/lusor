---
name: localsend
description: Navigate LocalSend on Android to prepare and review a text selection, find the receiving screen, and recover safely when the screen changes.
keywords: [localsend, nearby files, text transfer, selection, send, receive, flutter]
platform: android
app_package: org.localsend.localsend_app
---

# LocalSend on Android

Open `app://org.localsend.localsend_app`. Use the labeled `Receive`, `Send` and `Settings` destinations. Read the current screen before acting, including dialogs. Do not use nearby device aliases as proof of identity.

## Prepare a text selection

1. On `Send`, inspect `Selection` first. If selection already contains files, review the count and existing items. Do not overwrite or clear them just to start a new task.
2. If the selection is empty, tap `Text`. If it already has items and the user wants to add another, tap `Add` and choose `Text`.
3. In `Type message`, fill the text field with only the requested text. Verify visible content and get a fresh screen once the keyboard appears, since the dialog buttons move. Then tap `Confirm` to stage it. `Confirm` here adds to the selection, not a transfer. `Cancel` discards only the unconfirmed input.
4. Confirm the `Files:` count increased by one and size is nonzero. Tap `Edit` to inspect the staged items and match the message preview and byte size. On the Selection page, the pencil icon opens the existing text in `Type message`; `Cancel` leaves the staged item unchanged. If interrupted, inspect what is already staged before retrying; never add the same intended item twice blindly.
5. Stop at the staged selection unless the user explicitly approves sending it to a particular verified recipient. Never select a nearby device merely because it is first in the list. Do not enable link sharing, Quick Save, or change encryption settings as a workaround.

## Recover without sending

A state snapshot's element references are generation scoped. After a modal closes, navigation changes, or a stale reference error, read the current screen, locate the intended control by its visible label, and check that it is unique before tapping. If the Android UI tree times out, capture a fresh screenshot and use screen mode only when the intended control and current app are unambiguous. Recheck after typing, since the keyboard can move or cover controls. Do not replay an entire action sequence blindly. If an item already exists and matches the intended result, stop. Ask before removing, clearing, sending or sharing existing user content.

## Receive

`Receive` shows the device identity and a `Receive via link` control. Do not change receive permissions, create a receive link, accept transfers or expose the device name or address without user authorization.
