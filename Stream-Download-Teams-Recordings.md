[English](Stream-Download-Teams-Recordings) | [简体中文](流式下载他人主持的-Teams-会议录像)

# Stream-Download Teams Meeting Recordings Hosted by Others

Teams meeting recordings are stored in the **organizer's** OneDrive or SharePoint. When the organizer (or a tenant policy) blocks downloading, the Teams web app only lets you play the recording — not download it. ShareOneList ships a built-in **streaming extractor**: as long as you have playback permission, you can save the recording as a local MP4 file.

## How it works

While ShareOneList's embedded player plays a recording, the video is streamed as DASH segments. The app captures those segments inside the web view, re-muxes them into an MP4, and writes it to disk through a local pipeline. No permission is bypassed — it simply saves what you are allowed to play.

## Steps

### 1. Open the Teams recordings list

Sidebar → **Files** → pick an account → **Meeting recordings**. ShareOneList aggregates every recording you can access, including ones shared by other people:

![Teams recordings list](images/shot-recordings.png)

### 2. Open the embedded player

Click a recording to open the preview. The **video-camera icon** in the toolbar (top-right) is the "Save recording (streaming extractor)" button:

![Embedded player](images/shot-preview.png)

### 3. Play for a few seconds first

Hit play so the player starts pulling the stream. The extractor button becomes clickable once capture is ready (hovering it will tell you to play a few seconds first).

### 4. Click the camera icon to save

Pick a location in the save dialog and confirm. **Keep the tab open and keep the video playing** while the extraction runs; a "Recording saved" notice appears when it finishes:

![Saved](images/shot-streaming.png)

## FAQ

- **The button is disabled?** Play the video for a few seconds first — capture becomes ready during playback.
- **When do I need the streaming extractor?** If downloading is not restricted, just use the download icon in the toolbar. The extractor is for recordings blocked by policy (e.g. hosted by someone else with block-download enabled).
- **DRM-protected recordings cannot be saved**; the app tells you explicitly.
- **Slow download?** Adjust the segment download concurrency in **Settings → Teams Recording Downloads** (1–16, default 4). Higher is faster but may trigger server throttling.

> Only save content you are allowed to play, and respect your organization's compliance policies and copyright.
