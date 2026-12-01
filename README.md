# YouTube Study Focus

> I wish my browser would hide YouTube’s recommendations and comments while I watch a video.

YouTube Study Focus is a Chrome extension I built for myself as a college student. I use YouTube tutorials to study, and the recommendations and comments make it easy to get distracted. The extension lets me hide those sections and set a timer for a study session.

## What it does

- **Focus Mode:** Turn it on from the extension popup to hide the recommendation sidebar and comments on a YouTube video. Turn it off to show them again. The extension remembers your setting when you refresh YouTube.
- **Study timer:** Start a countdown for any whole number from 1 to 180 minutes. The countdown continues when you close the popup.
- **YouTube only:** The content script runs on `https://www.youtube.com/*`. The popup displays an unsupported-page message when you open it on another site or a Chrome settings page.

## Install in Chrome

1. On this repository’s GitHub page, click **Code → Download ZIP**, then unzip the downloaded file.
2. Open `chrome://extensions` in Chrome and turn on **Developer mode** in the upper-right corner.
3. Click **Load unpacked** and select the unzipped folder containing `manifest.json`.

Open a YouTube video and click **YouTube Study Focus** in Chrome’s Extensions menu. You can then turn on Focus Mode or start the study timer.

## Permissions

| Permission | Why the extension uses it |
| --- | --- |
| `storage` | Saves the Focus Mode setting and the timer’s end time so they persist when you close the popup or refresh the page. |
| `activeTab` | Gives the popup temporary access to the active tab’s URL when you invoke the extension, so it can tell whether the current page is YouTube. |
| YouTube content script match | Limits the script that hides recommendations and comments to `https://www.youtube.com/*`. |

## Live link

[YouTube Study Focus project page](https://azaz2005mzhu3.github.io/youtube-study-focus/)

The project page explains what the extension does and how to install it. The GitHub Actions workflow publishes `index.html` to GitHub Pages when changes are pushed to `main`.

## Tests

**Status: Acceptance tests run in Chrome.**

The table lists how to reproduce each test and what to check. To use the same installation process as a classmate, download the ZIP from GitHub and install it using **Load unpacked**.

| Test | Action | Expected result |
| --- | --- | --- |
| Default state | With a fresh installation, open a YouTube video and click the extension icon. | Focus Mode is off, the timer field defaults to 25 minutes, and the recommendation sidebar and comments are visible. |
| Focus Mode | Turn Focus Mode on while watching a YouTube video, then turn it off. | The popup shows that Focus Mode is on, and the sidebar and comments disappear. Both return when Focus Mode is turned off. |
| Unsupported page | Open the popup on a regular non-YouTube website, then on `chrome://extensions`. | Both pages show an unsupported-page message, and the Focus Mode toggle is unavailable. |
| Invalid timer input | Try to start the timer with a blank value, `1.5`, `0`, and `181`. | Each value is rejected with a message to enter a whole number from 1 to 180. None starts a countdown. |
| Persistence | Turn Focus Mode on, refresh the YouTube video page, and reopen the popup. | Focus Mode still shows as on, and recommendations and comments remain hidden. |
| Timer | Start a 1-minute timer, close the popup, wait at least 10 seconds, and reopen it. Open it again after the minute has elapsed. | Less than a minute remains the first time. After the timer expires, the popup shows it as inactive and displays no negative time. |

## User test

Charles Tong tested the extension with my help. He downloaded the ZIP, loaded the extension in Chrome, opened a YouTube video, turned Focus Mode on and off, and started a timer.

He said the installation instructions were clear, but following seven separate steps felt tedious. Based on his feedback, I grouped the instructions into three steps in `README.md` and `index.html`. The change is in [commit `086706d`](https://github.com/azaz2005mzhu3/youtube-study-focus/commit/086706d).

## Required AI-output question

In [commit `71fa439`](https://github.com/azaz2005mzhu3/youtube-study-focus/commit/71fa439), the AI’s first outline said that turning on Focus Mode would hide distractions. I revised it to describe what users should see in each state and added a specific action and expected result for each acceptance test.

I knew the outline needed more detail because a classmate following it would not know what to click or what to look for. For example, the persistence test now asks the tester to turn on Focus Mode, refresh the video page, and check both the popup setting and whether the recommendations and comments are still hidden.