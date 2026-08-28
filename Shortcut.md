1. Go to the Mac Shortcuts App -> All Shortcuts -> add new shortcut

2. Name the Shortcut "Save_Video"

3. Go to the Info tab on the right-hand sidebar
	- Inside the "Details" tab (the other two tabs are "Privacy" and "Setup"), check "Show in Share Sheet"
		- An action will automatically be added that says "Recieve Apps and 18 more from Share Sheet"

4. Unselect the options inside "Apps and 18 more" inside the "Recieve..." Shortcut until only "Files" remains checked

5. Change "... from Share Sheet" to be "from Quick Actions"

6. Leave "If there's no input: Continue"

7. Add a "Run Shell Script" action below the "Recieve...". The two actions will be connected by a line.

8. The Shell script is below. Select the following options for the "Run Shell Script" action:
	- Shell: zsh
	- Input: Shortcut Input
	- Pass Input: as arguments
	- Run as Administrator: no (leave unchecked)


Shell script: 

```

#!/bin/zsh
set -euo pipefail

FFMPEG="/opt/homebrew/bin/ffmpeg"
if [[ ! -x "$FFMPEG" ]]; then
  osascript -e 'display dialog "ffmpeg not found at /opt/homebrew/bin/ffmpeg.\nInstall with: brew install ffmpeg" buttons {"OK"} default button "OK"'
  exit 1
fi

folder="${1:-}"
if [[ -z "$folder" || ! -d "$folder" ]]; then
  osascript -e 'display dialog "Expected a folder path as input.\nGot:\n'"${folder:-<empty>}"'" buttons {"OK"} default button "OK"'
  exit 0
fi

# Find the newest .mov in the folder (the recording you just made)
sleep 2
in_file="$(ls -t "$folder"/*.mov 2>/dev/null | head -n 1 || true)"
[[ -n "$in_file" ]] || exit 0

# Wait until the file stops growing (recording finishes being written)
last_size=-1
for _ in {1..20}; do
  size="$(stat -f%z "$in_file" 2>/dev/null || echo 0)"
  if [[ "$size" -gt 0 && "$size" -eq "$last_size" ]]; then
    break
  fi
  last_size="$size"
  sleep 1
done

base="$(basename "${in_file%.*}")"

# Prompt for output name (no extension)
name="$(
  osascript <<EOF 2>/dev/null || true
tell application "System Events"
  text returned of (display dialog "Name this MP4 (no extension):" default answer "$base" buttons {"Cancel","OK"} default button "OK")
end tell
EOF
)"
[[ -n "$name" ]] || exit 0

# Sanitize: trim whitespace, convert whitespace -> underscores, remove disallowed chars,
# collapse repeats, and avoid leading/trailing dots/underscores.
name="${name//$'\r'/}"
name="${name//$'\n'/}"

# trim leading/trailing whitespace
name="$(printf '%s' "$name" | sed -E 's/^[[:space:]]+//; s/[[:space:]]+$//')"

# whitespace -> underscores
name="$(printf '%s' "$name" | tr -s '[:space:]' '_' )"

# remove characters that are troublesome in filenames (macOS only forbids ":" and "/" strictly,
# but these are commonly problematic across tools/shells)
name="$(printf '%s' "$name" | sed -E 's/[^A-Za-z0-9._-]+/_/g')"

# collapse multiple underscores, and trim leading/trailing underscores/dots
name="$(printf '%s' "$name" | sed -E 's/_+/_/g; s/^[._-]+//; s/[._-]+$//')"

# fallback if it becomes empty
[[ -n "$name" ]] || name="$base"

out_file="$HOME/Documents/Screen_Recordings/${name}.mp4"

i=1
while [[ -e "$out_file" ]]; do
  out_file="${folder}/${name}-${i}.mp4"
  ((i++))
done

# Convert to web-friendly MP4 720p30
"$FFMPEG" -y -i "$in_file" \
  -vf "scale=-2:720,fps=30" \
  -c:v libx264 -preset medium -crf 23 -pix_fmt yuv420p \
  -movflags +faststart \
  -c:a aac -b:a 128k \
  "$out_file"

# Delete the original .mov
osascript -e 'tell application "Finder" to delete POSIX file "'"$in_file"'"' >/dev/null 2>&1 || true

```


