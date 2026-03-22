# YouTube Transcript Downloader

Automated YouTube transcript downloader using GitHub Actions.

## How to Use

### Method 1: Create an Issue

1. Go to [Issues](../../issues)
2. Click "New Issue"
3. Title: `Download: https://www.youtube.com/watch?v=VIDEO_ID`
4. Wait a few minutes
5. GitHub Actions will download the transcript and reply in the issue

### Method 2: Manual Workflow Trigger

1. Go to [Actions](../../actions)
2. Select "Download YouTube Transcript" workflow
3. Click "Run workflow"
4. Enter the YouTube video URL
5. Download the transcript from the Artifacts

## Features

- ✅ Completely free
- ✅ No proxy needed
- ✅ Runs on GitHub's infrastructure
- ✅ Automatic subtitle extraction
- ✅ Clean text output (no timestamps)

## Example

Create an issue with title:
```
Download: https://www.youtube.com/watch?v=73Z0Iz5_uj8
```

The bot will automatically:
1. Extract the video ID
2. Download English subtitles
3. Clean the text
4. Post the result as a comment
5. Upload full transcript as artifact

## Limitations

- Only works if the video has subtitles/captions
- English subtitles by default
- GitHub Actions has usage limits (2000 minutes/month for free)

## Credits

Powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp)
