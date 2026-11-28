# TetherOps

A free Windows app for MSP service delivery managers. It shows which client update is due next during an incident, drafts one for each contact and keeps a record of what was sent.

Website: https://www.tetherops.co.uk

## Download

[Download the latest installer](https://github.com/littlem396-sys/tetherops/releases/latest) for Windows 10 and 11 (64-bit).

On the release page, open **Assets** and choose the file ending in `-x64.exe`.

## Before you run it

The installer is not code-signed yet, so Windows SmartScreen will show a warning. Check the file first:

1. Download the installer and `SHA256SUMS.txt` from the same release.
2. In PowerShell, run `Get-FileHash .\TetherOps-Setup-<version>-x64.exe -Algorithm SHA256`, using the name of the file you downloaded.
3. Compare the result with the value in `SHA256SUMS.txt`. The same value is shown on the website.
4. If they match, run the installer. On the SmartScreen warning, select **More info**, then **Run anyway**.

If they do not match, do not run the file.

## About

- Free, including for commercial use. No account and no client limit.
- Your records stay in an encrypted workspace on your own PC.
- AI drafting is optional and uses your own key.

This repository holds the installer downloads only. The source code is not published here.

Questions and feedback: [Mike Little on LinkedIn](https://www.linkedin.com/in/mikelittle1597/).
