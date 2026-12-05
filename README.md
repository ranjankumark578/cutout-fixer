# cutout-fixer
Rebuilds circled areas of a background-removed PNG from the original photo (`fix_cutout.py`).

## Inputs (put in `inputs/`)
- `cutout.png`     cutout with blue circles drawn on it
- `original.jpg`   untouched original photo
- `screenshot.jpg` phone screenshot of the stage-1 result with new blue circles

## Run on GitHub
Actions -> **fix-cutout** -> Run workflow -> download **fixed-png** from Artifacts.

## Run locally
    pip install -r requirements.txt
    python fix_cutout.py --cutout inputs/cutout.png --original inputs/original.jpg --screenshot inputs/screenshot.jpg --out outputs/fixed_v2.png
