# Pirate Lens

Review Sea of Thieves pirates on Windows, compare candidates, and keep the final choice in your hands.

**[Download Pirate Lens 1.9.3 for Windows x64](https://github.com/Toetjesman/PirateLens/releases/download/v1.9.3/PirateLens-1.9.3.exe)**  ·  [Release details](https://github.com/Toetjesman/PirateLens/releases/tag/v1.9.3)

The standalone executable includes the .NET desktop runtime. Choose **PirateLens-1.9.3.exe** under **Assets** if you use the release page. GitHub's automatic source archives contain the files in this download repository and do not include the application.

## Get started

1. Save **PirateLens-1.9.3.exe** and open it on Windows 10 version 2004 or newer, including Windows 11. The executable is unsigned. Only run it if you trust the publisher.
2. Select **Offline demo** to check the interface without an API account or game input.
3. For window issues, load the Infinite Pirate Generator and select **Game window → Test focus**. Keep the game visible. This test stays local and sends no game keys.
4. For a read-only review, supply your own DeepSeek API key and choose **Screenshots** or **Check view**. API calls cost money and send screenshots and references to DeepSeek. If you enable personal examples, reviews can include your calibration images.

## Running for four hours

In **Game window**, set **Hours** to **4** and **Rounds** to **0**. Set **Budget** to **0** only if you want no spending limit. A positive round or budget limit can finish the run early. The timer starts after the initial capture, includes recovery waits and lets the current wheel finish. Hold **F8** to stop.

Keep the generator visible in front, with the PC on reliable power and the session unlocked. During **Start cycle**, Pirate Lens [asks Windows to keep the computer and display awake](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadexecutionstate) and releases the request when the cycle ends. The request does not override intentional sleep, a closed lid, a screen saver or a lock.

### What can recover

- After a redraw, the app samples the screen for 350 ms to 1.4 seconds beyond the configured draw delay before checking the new pirate. It can take up to three observations to resolve unclear menu details without repeating a key.
- If an open pirate changes during a grading recheck, Pirate Lens discards the provisional scan. It must verify a stable open pirate and the original redraw when applicable, then scan all eight positions before changing favorites. This can happen once per wheel. A second conflict stops the run.
- Live network and service retries wait at least 2, 15 and 60 seconds respectively for consecutive failures. A server-requested delay of up to 180 seconds is honored. All failures share the four-attempt cap per observation. A fresh comparison must confirm the game state before input after a network delay. Recovery can add time and paid API calls.
- A temporary blank frame or capture timeout can restart capture of the same game window. If the menu footer changes during a live grading sequence, a fresh sequence can start once after the original menu, pirate and favorite state are verified.
- A failed private history write warns once. A locked shortlist gets a replacement retry and then an alternate filename. A failure to save a completed wheel stops further edits and keeps the last successful file.

### When it still stops

An uncertain keypress, a conflicting favorite state, a missing saved pirate, a failed turn or redraw, a closed or moved window, a focus loss lasting 60 seconds, unresolved evidence or repeated interruptions can still stop the run. API access problems, insufficient balance, exhausted retries and unavailable storage can also end it. An uninterrupted session is not guaranteed. Pirate Lens never makes the final pirate selection.

Use **Activity log** to check **wheel.rescan** and **wheel.rescanned**, **service.resumed**, **capture.reset**, **capture.recovered** and any final error. Open the last saved shortlist and compare it with the game before restarting an interrupted run.

## When the picture changes before Next

Before sending a key, Pirate Lens checks both the center of the image and the menu lettering at the bottom. A change in the center can have several causes, including a different pose or a transition.

If the center difference exceeds 19 before **Next** and the footer looks stable, Pirate Lens waits 450 ms and captures a fresh view. An extra paid DeepSeek comparison must confirm the same pirate, the generator and the expected favorite state. Pirate Lens checks the picture again after that response before allowing the pending key once. This does not regrade the pirate. Uncertain results, changed controls or repeated large movements stop the action. Favorite toggles and redraws still stop immediately on a large change.

The Activity log shows **wheel.recheck** when the check starts, **wheel.recovered** when it passes, **wheel.discard** if a focus switch invalidates it and **wheel.blocked** when the key is withheld. Review mode, timing settings and recent checks appear in the copied report. **Check view** is read-only and does not exercise the pre-key check.

## If a DeepSeek review stops

Use **Face review → Thorough** and **Game window → Check view** to test a complete review without game keys. This uses the paid API. **Test focus** checks the window only.

HTTP 200 means DeepSeek replied. Pirate Lens also checks each required result before accepting a grade. If the format is wrong, version 1.9.3 can ask for a corrected assessment of the same captured images. Each assessment has at most four attempts, including connection retries. Extra attempts can increase time and cost. Menu and comparison reads have one format retry.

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

This is an unofficial tool. The 1.9.3 build passed offline simulations. Accuracy and behavior in a live game can vary.

## Verify the download

From the folder where you saved the EXE, run this in PowerShell.

    Get-FileHash -Algorithm SHA256 -LiteralPath .\PirateLens-1.9.3.exe

The SHA-256 for version 1.9.3 is `eb3e8879ea9fc62668aeececf8f63f351a8639de3a00f10b8aabcd8e2e985b73`.
