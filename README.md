# IHTS media tree

Binary media for Internet History, Technology, and Security.
This folder lives at `/Users/csev/Desktop/teach/ihts-media`.
`lessons-items.json` `media` paths are relative to this directory.

Sources were left in place. Files here are APFS clones (`cp -c`) of:

- `/Users/csev/Desktop/teach/ihts-26-media`
- `/Users/csev/Desktop/teach/ihts-26-tech-sec`
- a few interview/graduation masters from `/Users/csev/Desktop/publish/media`
  that the current lessons still name and that the 2026 folders do not contain

Original filenames are unchanged, including the funky ones (`Mosiac`, `Klienrock`).

## Layout

```text
ihts-media/
  00-Intro/
  01-Dawn/
  02-Networking/
  03-Internet/
  04-Web/
  05-Growth/
  06-Link/
  07-TCP/
  08-App/
  09-Security/
  10-WebSec/
  11-Final/
  90-Extras/
  captions/           # srt/vtt/txt next to the same relative path
  whisper/ihts-whisper-vocabulary.txt
  media.yaml
  media.env
  README.md
```

The 2026 history and tech/sec exports were flat numbered folders. This tree
groups them the way PY4E / CA4E do: one folder per section, files inside.

## Lessons mapping notes

The live course still uses the Coursera-era `lessons-items.json` titles.
The 2026 folders are a recut. Tech and security lectures line up well.
History lectures often keep the same topic and a different length.

Left without a `media` entry, because there is no honest single file:

- Welcome to the Class (`2021-11-28-New-Intro-1080.m4v` was never found)
- Cernettes: Collider
- Building the Web Around the World (old long combined cut)
- Reflecting on Mosaic
- The Web, the World, and the Economy
- Wrap Up
- Diffie Hellman Merkle US Inventors Hall of Fame

`Security Public/Private Key - Secure Sockets` points at
`10-WebSec/DD-04-B-Security-SSL.mp4`. The 2026 recut split that lecture
and added `DD-04-A-Security-SSL.mp4`.
