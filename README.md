# Vyntra Studio

A browser-based video editing workspace built with Vite. Run `npm install` and `npm run dev` to start the app.

## Features
- Import local video, image, and audio assets (kept in the browser session)
- Preview clips, add them to a visual timeline, select clips, adjust trim points, duration, volume, and opacity
- Add editable title text and apply preview filters
- Change canvas aspect ratio, timeline zoom, playback controls, and export a video clip as WebM using the browser's MediaRecorder API

Export and media processing run locally in the browser; support depends on the browser's available media codecs. The current export captures the first video clip on the timeline.
