# VibeWebAgent-Screenshots

This repository stores screenshot artifacts from Vibe Browser PR testing workflows.

## Structure

- `pr-{number}/` - Screenshots from specific pull request
  - `screenshot-{timestamp}.png` - Individual screenshots with timestamps
  - `test-results-{timestamp}.txt` - Test logs and results

## Usage

This repository is automatically managed by GitHub Actions workflows. Screenshots are:

1. Generated during PR testing
2. Uploaded with organized naming structure
3. Referenced in PR comments using raw.githubusercontent.com URLs
4. Stored efficiently using Git LFS

## Git LFS

All image files are stored using Git LFS for optimal performance:
- PNG, JPG, GIF, WebP images tracked automatically
- Efficient storage and transfer
- Fast clone/fetch operations

## Access

Screenshots are publicly accessible via raw URLs:
```
https://raw.githubusercontent.com/vibebrowser/VibeWebAgent-Screenshots/main/pr-123/screenshot-20240101-120000.png
```

## Retention

- Images are kept permanently for historical reference
- Old images can be cleaned up manually if needed
- Repository size monitored via Git LFS usage

## Security

- No sensitive information stored in screenshots
- Public repository for transparency
- Automated uploads only via GitHub Actions
