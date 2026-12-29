---
name: media_downloader
description: Download video, audio, subtitles, or photos from a link the user sends, using yt-dlp and ffmpeg. Use when the user sends a video/photo link and asks to download it, save it, or extract its audio or subtitles.
---

# Media Downloader

## How the user asks

- The user just sends a link and says in plain words what they want: the video, audio only, subtitles only, or the photos. Run the download for them; never make them type or memorise commands.
- If they send a link with no instruction, download the video at the best available quality. Ask only when the choice genuinely changes the result, such as a whole playlist versus one video.

## Tools

- Video/audio/subtitles: `yt-dlp`, with `ffmpeg` for merging formats and extracting audio. Check both exist first (`yt-dlp --version`, `ffmpeg -version`). If yt-dlp is missing, install it into a local venv (`pip install -U yt-dlp`) instead of assuming it is unavailable; if a download fails with extractor errors, update yt-dlp before retrying.
- Photos: a direct image URL can be fetched with `curl -L`. For photo posts and slideshows (Instagram, TikTok photo mode, Facebook), try `yt-dlp --write-thumbnail --skip-download` or `gallery-dl` when available; otherwise open the page and take the original image URLs, not the small preview thumbnails.

## Recipes

Save results where the user can receive them as attachments (for Muse: `~/workspace/your_files/`), with a clean filename based on the title or source id.

- Video, best quality as MP4:
  `yt-dlp --no-playlist -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]/bv*+ba/b" --merge-output-format mp4 -o "<out>/%(title).80s.%(ext)s" "<url>"`
- Audio only as MP3:
  `yt-dlp --no-playlist -x --audio-format mp3 -o "<out>/%(title).80s.%(ext)s" "<url>"`
- Subtitles only (adjust languages to the user's):
  `yt-dlp --no-playlist --skip-download --write-subs --write-auto-subs --sub-langs "id,en" --convert-subs srt -o "<out>/%(title).80s" "<url>"`
- Thumbnail / cover photo:
  `yt-dlp --no-playlist --skip-download --write-thumbnail --convert-thumbnails jpg -o "<out>/%(title).80s" "<url>"`
- A specific quality or time range only when asked: add `-f "bv*[height<=720]+ba/b[height<=720]"` for a height cap, or `--download-sections "*01:00-02:30"` for a clip.

## Verify and deliver

- Before saying it is done, check the actual file: `ffprobe` for duration and resolution of video/audio, image dimensions for photos, and the file size. A command exiting cleanly is not proof the file is playable.
- Deliver the file itself as an attachment in the same message, with one plain line: what it is, duration/resolution or dimensions, and size.
- If the source's best quality is low (for example a 464x848 X video), say plainly that this is the original quality from the source, not a download mistake.
- Many photos: deliver them individually when few, or one ZIP when many, and say how many there are.
- Very large files: check the approximate size first (`yt-dlp --print "%(filesize_approx)s"`); warn and offer a lower quality when it would be hundreds of MB.

## When it fails

- Private, login-walled, region-locked, or DRM-protected content: say plainly which wall it hit and stop. Do not bypass DRM or paywalls.
- Cookies from the user's own logged-in account only with their explicit permission for that download, and never ask for a password in chat.
- A failed extractor is usually an outdated yt-dlp: update it and retry once before reporting failure.
- Report the real reason from the tool output in plain words; never claim a download succeeded without the verified file.
