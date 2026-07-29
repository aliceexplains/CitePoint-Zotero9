# CitePoint-Zotero9
CitePoint (Zotero 9 Fork)

PowerPoint citations powered by Zotero.

CitePoint is an experimental Windows PowerPoint add-in that connects to a local Zotero Desktop library. It lets users search Zotero items, insert citations into slides, switch citation styles, and generate slide-level numeric references.

This is a fork of farukytkn's original CitePoint (originally built for Zotero 8, Turkish UI), updated for compatibility with Zotero 9, translated to English, and extended with several new features and bug fixes.

Current Status

Windows PowerPoint classic add-in: PPAM/PPA
Zotero companion add-on: Zotero 9.x
Current PowerPoint add-in version: 0.1.32
Current Zotero companion version: 0.2.9

macOS support is not included yet.

Main Features

Search Zotero items from PowerPoint.
Select one or multiple sources in the picker.
Filter by Zotero collections — browse a specific folder instead of scrolling your entire library.
Insert APA, Chicago author-date, or IEEE-style numeric citations.
Refresh tracked citation groups after changing style.
Generate a slide-level numeric reference box, positioned so it doesn't appear in Slide Show or PDF exports.
Convert numeric citations such as [1,2,3] to superscript with one button.
Automatically group adjacent citations with commas and en-dashes (e.g. 1,2 or 1-3) instead of listing each one separately.
Bibliography formatted in proper AMA/Vancouver style, with automatic NLM-style journal abbreviation.
Full English UI.

Quick Install

Download the latest release from GitHub and install both parts:

Install the Zotero companion .xpi in Zotero:
Tools > Add-ons > gear icon > Install Add-on From File.
Restart Zotero.

Install the PowerPoint .ppam add-in:
close PowerPoint, then run install-ppam.ps1 from the release folder.
Reopen PowerPoint.

In PowerPoint, use the Add-ins > CitePoint toolbar.

Zotero must be open while using CitePoint.

Credit

Built on top of the original CitePoint by farukytkn — thank you for the foundational work this fork builds on.

Important Notes
CitePoint is not an official Zotero or Microsoft product. It is a community prototype that uses Zotero locally on the same computer.
The project is currently focused on easy GitHub distribution for personal and small-community use. It is not published on Microsoft AppSource.
License
MIT
