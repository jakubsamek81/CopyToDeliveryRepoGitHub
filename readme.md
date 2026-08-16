# CopyToDelivery
A small cross-platform Python utility that builds "delivery" folders by copying files and folders (including files inside .zip/.zipx/.7z archives) according to an XML configuration. Intended for developers or release engineers who need to assemble deliverables from project artifacts on Windows or Linux.

## Author
Jakub Samek

## Quick summary
- Script: CopyToDelivery.py — main script. Reads an XML config and performs copies, optional renames, and extraction from archives.
- Example configs: Configs/CopyToDeliveryExampleConfig_linux.xml and Configs/CopyToDeliveryExampleConfig_windows.xml
- Example sources: CopyToDeliveryExampleSource/ (small sample files and archives)
- Bundled helpers: 7zip_linux_unpacked/ and 7zip_windows_unpacked/ (local 7-Zip CLI binaries used by the script)
- Versions history: CopyToDeliveryVersions/ (older example configs / evolution)

## Requirements
- Python 3.x (tested on both Linux and Windows)
- 7-Zip command-line (7zz or equivalent) reachable at the path set in the config (PathToZip). The repo contains example 7-Zip binaries in the 7zip_* directories.
- Filesystem permissions to read source files and create/delete the delivery folder and temp/unzip folder.

## How it works
The script's entry point is at the bottom of CopyToDelivery.py (the Main section). On run it sets up the script start directory and default config path, prompts for a configuration XML path (with a sensible default), then executes two main steps:

1) collect configuration and environment (colect_copy_data):
- Parses the provided XML config into an ElementTree.
- Resolves DeliveryPath, PathToZip and PathToTemp (supports absolute and relative path_type).
- Checks preconditions listed under ConditionsForContinue.
- Applies ReplaceConst entries (direct replacements) and ReadReplaceConst entries (reads files and applies a regex to derive replacement values).
- Verifies or creates the temp directory and the 7-Zip path.
- Returns a structured copy_data dict used by the copy phase.

2) perform the copy actions (perform_copy):
- Prepares the target delivery folder: deletes it if DeleteIfExist="yes" (or prompts), then creates it.
- Optionally creates subdirectories listed in DeliveryPathSubDirs.
- Iterates the CopySet: for each WhereTarget it resolves the target path (relative/absolute) and loops all WhatSourceItem entries.
- For each source item it resolves the source path (supporting relative/absolute and globs), detects archive-references (.zip/.zipx/.7z) and, if present, extracts the archive contents into PathToTemp using the configured 7-Zip CLI, then works on the extracted files.
- Uses glob matching to expand patterns; for directories it copies recursively, and for files it copies into the destination (shutil.copy2). If copy_type="rename" the source file is copied to the specified target filename.
- Reports missing sources and continues with other items.

The script uses straightforward os, shutil, glob, and subprocess/os.system calls (for 7-Zip). There are print() calls for progress; no structured logging by default.

## Possible copy cases (examples supported by configs)
- Copy a specific file from a relative source path to a relative target subdirectory.
- Copy a specific file from an absolute source path to an absolute target path.
- Copy a specific file into the root of the delivery folder.
- Copy an entire folder and its contents recursively (using directory paths).
- Copy multiple files matching a glob (e.g., suba/*.xml).
- Copy and rename a single file in the destination (WhereTarget with copy_type="rename").
- Copy a single file out of an archive (e.g., TestZip.zip/subZipA/file.txt).
- Copy multiple files or whole directories from inside archives (e.g., TestZipx.zipx/subDir/*).
- Handle different archive types: .zip, .zipx, .7z (script extracts archive to temp then copies requested files).
- Wildcard recursive copies (e.g., subc/*) — folder contents are copied recursively.
- Replace placeholders in config paths using ReplaceConst and ReadReplaceConst (supporting regex extraction from files).
- Test/error cases included in examples (missing source file, incorrect rename target) — script prints errors and continues.

## How to run
1. Clone the repository:
```text
git clone https://github.com/jakubsamek81/CopyToDeliveryRepoGitHub.git
```text
cd CopyToDeliveryRepoGitHub
```

2. Run the script:
   Linux / macOS:
```text
python3 CopyToDelivery.py
```
   Windows (PowerShell / CMD):
```text
python CopyToDelivery.py
```

   The script will prompt:
- "Please enter path to xml config file [<default>]:"
     Press Enter to use the default (Configs/CopyToDeliveryExampleConfig_linux.xml) or provide a path to another config.

## Configuration notes
- Default config path used by the script is Configs/CopyToDeliveryExampleConfig_linux.xml (change to the windows example if running on Windows).
- path_type attributes:
  - relative: paths are interpreted relative to the script start directory.
  - absolute: full filesystem paths.
- When a source WhatSourceItem contains an archive path like /path/TestZip.zip/subDir/file.txt the script will:
  - extract the archive to PathToTemp, then copy the requested files from the extracted content.
- DeleteIfExist="yes" will remove the target delivery folder before creating it.
- ReplaceConst and ReadReplaceConst allow replacing placeholders in the XML with explicit values or values read (via regex) from other files.

## Troubleshooting
- If the script fails to find the 7-Zip binary, ensure PathToZip in the XML points to an executable (e.g., repo/7zip_linux_unpacked/7zz) and that file is executable.
- Permission errors when deleting or creating directories may require elevated privileges or adjusting ownership.
- On Windows, path separators and drive letters matter — test configs with the windows example file in Configs/.
- The script uses os and shutil operations — very large folders may take time and require sufficient disk space in PathToTemp.

## Safety and behavior
- The script can delete existing delivery folders (DeleteIfExist). Use the sample config and example source to test before applying to production data.
- There are limited checks for invalid paths in the config; malformed or non-existent source patterns are reported on stdout but may not stop the whole run.

## Version history
- 1.0 - Introduction (basic copy functions, ready for windows and linux systems)
- 2.0 - Replace const
- 3.0 - Add zip files
- 4.0 - Readme documentation
Planned next development steps
- Implement structured logging to an output log file

## Where to start testing
1. Run the script with the provided linux or windows example config.
2. Inspect the delivery folder created adjacent to the repository working directory.
3. Tweak Configs/CopyToDeliveryExampleConfig_*.xml to match your real source/destination layout.
