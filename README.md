# StudioX Professional PWA

A local-first, installable PWA editing prototype with a media bin, multi-lane timeline, clip selection/reordering, trim points, split, text layers, basic transform/opacity/chroma-key settings, simple color controls, project settings export/import and WebM canvas recording.

## Run
Serve this folder from localhost or HTTPS. GitHub Pages works after uploading all files to the repository root and enabling Pages.

## Current limitations (important)
This is a functional starter editor, not a Premiere Pro replacement. The timeline currently uses a simplified sequential preview/render path. Multi-track compositing, full audio mixing, accurate transitions, GPU effects, true chroma key, MP4/H.264 export, FFmpeg integration, proxy workflows, AI transcription/segmentation and full project media relinking are not yet implemented. Project JSON saves edit settings but not original media; re-import media after loading. WebM export depends on browser MediaRecorder support and is rendered in real time.

## Privacy
Media is processed locally in the browser in this build. Do not put private media in a public GitHub repository.
