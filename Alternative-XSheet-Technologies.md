This page provides references to alternative Exposure Sheet technologies, focusing on open source solutions.

# Open Cel Animation (OCA)

Open Cel Animation (.oca) is a free, open file format used to transfer traditional, frame-by-frame animation data between different digital art and editing programs.

Documentation may be found at [OCA, The Open Cel Animation format](https://oca.rxlab.guide/).

## How the Format Works

* Standard Files: It uses a simple folder containing standard image files and text files written in JSON.
* Open Standard: Anyone can create tools to read or write .oca files without paying fees.
* Full Data Retention: It saves keyframes, layer setups, blending modes, and timing sheets instead of just flat video.

## Supported Software

You can export and import .oca files across multiple creative programs:

* Krita: Used for drawing and creating the initial animation.
* Blender: Used for 3D staging and compositing.
* Adobe After Effects: Used for post-processing and effects.
* Others

## Unofficial Extension

Here is an example of an extension: https://codeberg.org/OCA/OCA.

# Exchange Digital TimeSheet (XDTS)

XDTS is a Celsys Standard Format.

## What it is

An open, software-agnostic file format for digital exposure sheets, developed by Celsys in collaboration with Toei Animation.

## Benefits

* Works with multiple animation apps (e.g., Clip Studio Paint and OpenToonz) 

Supports automation, integration with production tools, and smooth data exchange.

Used by studios like Nippon Animation and MOTHER.

Open-source use: The format itself is open, and tools like _KritaToXDTS_ export Krita layers as image sequences with timing data saved in .xdts for use in Clip Studio Paint, OpenToonz, and more.

## XDTS Extension

The XDTS and unofficial extension information has been captured at https://github.com/shun-iwasawa/XDTS-uext.

## XDTS Viewer

There is an OpenToonz viewer that allows read-only viewing of the XDTS file: https://github.com/opentoonz/xdts_viewer.
