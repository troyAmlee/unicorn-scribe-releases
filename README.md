# Unicorn Scribe

Local transcription for microphone and call audio, with saved sessions,
editable text, synchronized playback, and optional speaker labels.

**Download: https://troyamlee.github.io/unicorn-scribe-releases/**

This repository only hosts installers and the download page. Installed copies
of the app check this repository's latest release for updates.

Version 0.5.6 fixes crashes on Windows. The 0.5.5 GPU installer crashed on
every NVIDIA card except the RTX 40-series, and both Windows installers needed
a processor with AVX-512. The GPU installer now runs on RTX 20-series cards and
newer and on the GTX 16-series; older NVIDIA cards use the regular installer.
Windows installers also bring their own Visual C++ runtime, and every run
writes a log file that records crashes (**Settings → Open logs folder**).

Version 0.5.5 added direct transcript editing with autosave and undo/redo, an
accuracy pass with reviewed changes and word timing, automatic speaker
separation after Stop, and tentative name suggestions from meeting cues. It
also fixed duplicate refinement panels and a crash when deleting characters
from a speaker name.

For playback or speaker separation, enable **Save audio** before recording.
Speaker setup downloads about 47 MB once. Names need confirmation; rerun with a
known call-speaker count or merge labels if one voice gets several labels.
**Call speakers → Save count** remembers that count for automatic processing and
reruns. Count people who actually speak in the call audio, excluding silent
attendees; adjust it for each meeting, or clear and save to estimate it. Automatic
grouping is less fragmented and leaves very short voice fragments unassigned
while retaining their transcript words.

Recognition and speaker processing run locally. The app does not upload audio
or transcripts. A separate cloud-sync service can upload saved sessions if you
choose a synced storage folder.

<!-- This file is synced from site/ in the private source repo by
     .github/workflows/site.yml. Edit it there, not here. -->
