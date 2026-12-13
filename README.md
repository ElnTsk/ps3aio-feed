# PS3 AIO Toolset - update feed

This repository is the update feed for the PS3 AIO Toolset. It holds the current
build and one text file. There is no source here.

  version.txt   what the shipped exe reads at launch
  *.exe         the current build
  index.html    the download page, served by GitHub Pages

The toolset reads `version.txt`, compares it to the version compiled into the
exe, and installs the newer build itself. Publishing a release means replacing
these files - `publish.ps1` does it.

The toolset source lives in a separate private repository.

Original tools by Aldostools. Updated to Rust by ElonTusk.