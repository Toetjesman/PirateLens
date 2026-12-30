# Pirate Lens

Review Sea of Thieves pirates on Windows, compare candidates, and keep the final choice in your hands.

**[Download Pirate Lens 1.9.2 for Windows x64](https://github.com/Toetjesman/PirateLens/releases/download/v1.9.2/PirateLens-1.9.2.exe)**  ·  [Release details](https://github.com/Toetjesman/PirateLens/releases/tag/v1.9.2)

The standalone executable includes the .NET desktop runtime. Choose **PirateLens-1.9.2.exe** under **Assets** if you use the release page. GitHub's automatic source archives contain the files in this download repository and do not include the application.

## Get started

1. Save **PirateLens-1.9.2.exe** and open it on Windows 10 version 2004 or newer, including Windows 11. The executable is unsigned. Only run it if you trust the publisher.
2. Select **Offline demo** to check the interface without an API account or game input.
3. For window issues, load the Infinite Pirate Generator and select **Game window → Test focus**. Keep the game visible. This test stays local and sends no game keys.
4. For a read-only review, supply your own DeepSeek API key and choose **Screenshots** or **Check view**. API calls cost money and send screenshots and references to DeepSeek. If you enable personal examples, reviews can include your calibration images.

## When the picture changes before Next

Before sending a key, Pirate Lens checks both the center of the image and the menu lettering at the bottom. A change in the center can have several causes, including a different pose or a transition.

If the center difference exceeds 19 before **Next** and the footer looks stable, Pirate Lens waits 450 ms and captures a fresh view. An extra paid DeepSeek comparison must confirm the same pirate, the generator and the expected favorite state. Pirate Lens checks the picture again after that response before allowing the pending key once. This does not regrade the pirate. Uncertain results, changed controls or repeated large movements stop the action. Favorite toggles and redraws still stop immediately on a large change.

The Activity log shows **wheel.recheck** when the check starts, **wheel.recovered** when it passes, **wheel.discard** if a focus switch invalidates it and **wheel.blocked** when the key is withheld. Review mode, timing settings and recent checks appear in the copied report. **Check view** is read-only and does not exercise the pre-key check.

## If a DeepSeek review stops

Use **Face review → Thorough** and **Game window → Check view** to test a complete review without game keys. This uses the paid API. **Test focus** checks the window only.

HTTP 200 means DeepSeek replied. Pirate Lens also checks each required result before accepting a grade. If the format is wrong, version 1.9.2 can ask for a corrected assessment of the same captured images. Each assessment has at most four attempts, including connection retries. Extra attempts can increase time and cost. Menu and comparison reads have one format retry.

Check **Activity log** for **api.retry** or **api.failed**. For a known missing or invalid field, the message identifies where the format failed. Unknown field names and the reply text stay out of shared reports. The run stops if the grade cannot be validated. A failed review cannot count as a rejection or cause a redraw.

## When another app takes focus

During **Start cycle**, Pirate Lens pauses game input for a temporary focus change. Leave the game in front or switch back to the original window within 60 seconds. It must remain stable for 1.2 seconds. Pirate Lens checks the generator, pirate identity and favorite indicator before allowing further input. Reviews of captured images may finish during a pause. A fresh comparison uses the DeepSeek API and can add to usage.

An amber countdown in the Pirate Lens footer and window title shows the remaining time to return. A separate green line shows the DeepSeek request phase, elapsed time or retry delay. Both waits can appear together.

If Windows Search holds the foreground for at least 0.6 seconds during a live pause, Pirate Lens verifies SearchHost's system path and the original game window before asking Windows once to bring the game back. Windows may decline. Switch back manually if needed. Other apps never trigger an activation request during a cycle.

The Activity log records **focus.restore** for the activation result, **focus.returned** when Pirate Lens first detects the game is back in front, and **focus.resumed** after revalidation. Copied summaries include recent return and recovery events.

A mismatch, unclear result, replaced window or repeated interruption can stop the run. If focus changes during a keypress, Pirate Lens attempts to release the key and stops so you can check the wheel. It never repeats an uncertain input.

To diagnose a recurring issue, open **Game window → Timing & diagnostics** and enable **Include blocking app names in logs** before starting. This optional setting is off at launch. When enabled, the report and copied summary may include names of processes that take focus or cover the game. Review them before sharing. Window titles and executable paths are excluded.

## Share a diagnostic report

Repeat the failing step, wait for it to finish or hold **F8** to stop, then open **Activity log**. Choose the matching run by time and mode and click **Export ZIP**. Click **Show ZIP** to locate the file in Explorer. Share that ZIP privately with the person helping you.

The ZIP includes a readable report and a timeline with timestamps, settings, API measurements, scores and game input checks. It excludes API keys, screenshots, local file names and raw model responses. Keep the separate **Run history** folder private. It can contain personal file names and screenshots.

## Before using live controls

Automating the game can put your account at risk. Review [Rare's guidance on macros](https://www.seaofthieves.com/community/forums/topic/78552/macros-against-the-rules/2). Use live input only where permitted. A redraw can permanently discard open pirates. Verify your bindings first. Hold **F8** to stop. You make the final selection.

This is an unofficial tool. The 1.9.2 build passed offline simulations. Accuracy and behavior in a live game can vary.

## Verify the download

From the folder where you saved the EXE, run this in PowerShell.

    Get-FileHash -Algorithm SHA256 -LiteralPath .\PirateLens-1.9.2.exe

The SHA-256 for version 1.9.2 is `256f35dca3aa50ec3c9666fde3f186a7db3dc91dbe09d04763412077fa26b4c6`.
