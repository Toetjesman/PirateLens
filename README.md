# Pirate Lens

Review Sea of Thieves pirates on Windows, compare candidates, and keep the final choice in your hands.

**[Download Pirate Lens 1.7 for Windows x64](https://github.com/Toetjesman/PirateLens/releases/download/v1.7.0/PirateLens-1.7.exe)**  ·  [Release details](https://github.com/Toetjesman/PirateLens/releases/tag/v1.7.0)

The standalone executable includes the .NET desktop runtime. Choose **PirateLens-1.7.exe** under **Assets** if you use the release page. GitHub's automatic source archives contain the files in this download repository and do not include the application.

## Get started

1. Save **PirateLens-1.7.exe** and open it on Windows 10 version 2004 or newer, including Windows 11. The executable is unsigned. Only run it if you trust the publisher.
2. Select **Offline demo** to check the interface without an API account or game input.
3. For window issues, load the Infinite Pirate Generator and select **Game window → Test focus**. Keep the game visible. This test stays local and sends no game keys.
4. For a read-only review, supply your own DeepSeek API key and choose **Screenshots** or **Check view**. API calls cost money and send screenshots and references to DeepSeek. If you enable personal examples, reviews can include your calibration images.

## Share a diagnostic report

Repeat the failing step, wait for it to finish or hold **F8** to stop, then open **Activity log**. Choose the matching run by time and mode and click **Export ZIP**. Click **Show ZIP** to locate the file in Explorer. Share that ZIP privately with the person helping you.

The ZIP includes a readable report and a timeline with timestamps, settings, API measurements, scores and game input checks. It excludes API keys, screenshots, local file names and raw model responses. Keep the separate **Run history** folder private. It can contain personal file names and screenshots.

## Before using live controls

Automating the game can put your account at risk. Review [Rare's guidance on macros](https://www.seaofthieves.com/community/forums/topic/78552/macros-against-the-rules/2). Use live input only where permitted. A redraw can permanently discard open pirates. Verify your bindings first. Hold **F8** to stop. You make the final selection.

This is an unofficial tool. The 1.7 build passed offline simulations. Accuracy and behavior in a live game can vary.

## Verify the download

From the folder where you saved the EXE, run this in PowerShell.

    Get-FileHash -Algorithm SHA256 -LiteralPath .\PirateLens-1.7.exe

The SHA-256 for version 1.7 is `752d2423d9d60723c296f39fd79e470a41ac90c14f6cf52a2744e1b033affe5b`.
