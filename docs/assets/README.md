# Assets

## Demo video

The demo is **not stored in this repository**. It lives on GitHub's attachment CDN and is
embedded in the README as a bare URL, which GitHub renders as an inline video player:

```markdown
https://github.com/user-attachments/assets/<asset-id>
```

That keeps a multi-megabyte binary out of the git history while still playing without leaving
the page.

### Replacing or adding a recording

1. Open a new issue in this repository (do not submit it)
2. Drag the video file into the comment box and wait for the upload to finish
3. Copy the `https://github.com/user-attachments/assets/...` URL it inserts
4. Close the tab without submitting — the asset URL stays valid
5. Paste the URL on its own line in `README.md`

### Encoding that uploads reliably

Large, high-resolution screen recordings often fail to upload. Downscaling to 1080p-wide with
`faststart` enabled cut the original 27 MB / 3840×2752 capture to under 4 MB with no visible
loss of text sharpness — worth doing before the upload rather than after a failure.

### Before recording

Check that nothing private is in frame — local file paths, tokens, other browser tabs,
notifications, or internal hostnames.
