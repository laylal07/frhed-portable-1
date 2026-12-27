<h1 align="center">Frhed Portable 1 - Portable Hex Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat&labelColor=24292e" alt="Version 2026.1"></p>
​
<p align="center"><i>Frhed Portable 1 - hex editor, binary diff, patch generation, byte-level editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Frhed Portable 1 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Install Wizard for Windows</h2>

<p align="center">
  <a href="https://laylal07.github.io/frhed-portable-1/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A firmware test engineer who has spent about six years poking at device images, bootloaders and vendor blobs with Frhed Portable 1. Most of that work is finding a byte offset, changing it, and proving the change was the only one.

## Opening question

> Q: What does a normal day with Frhed Portable 1 actually look like?

It usually starts with dragging a file straight onto the window, no dialog, and scanning the offset pane for the region I care about. I jump to an address, flip a few bytes, then immediately diff against the original so I can see whether I touched anything else by accident.
​
## On the workflow

> Q: How do you start a session on a new file?

Drop the file on the window and let it load, then set the offset display to hex before anything else. I find the byte range by searching for a known string in the search dialog, and I mark the region with a bookmark so I can come back after a reboot.

> Q: What happens in the middle of a long editing session?

This is where the file comparison window earns its keep. I keep the untouched reference open and run a compare after every edit batch, because comparing the whole file is the only honest check. The changed offsets show up in the diff view and I clear them one at a time.
​
> Q: How do you finish and hand something off?

I save the edited file under a new name, then use the patch generation to produce a small diff file instead of shipping the whole image. That patch gets attached to the test ticket. The original stays untouched, which matters when someone asks what exactly changed.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Bookmarks | worth learning early |
| Search dialog | hex mode over text mode |
| Regex search | overrated for byte work |
| Undo depth | raise it before long sessions |
| Auto reload | off, always |

## Closing question

> Q: What would you tell someone starting with Frhed Portable 1 today?

Turn off automatic reload on external change from day one. It sounds convenient until a build script rewrites the file under you and your marks and undo history point at offsets that no longer mean what they did. Keep the reference copy open separately and compare often.

## Notes

Frhed Portable 1 is distributed as a portable build of the Frhed hex editor. Frhed is an open source project; Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with the original authors.

<!-- m:738e6e111b -->

