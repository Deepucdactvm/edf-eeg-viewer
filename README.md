# edf-eeg-viewer
A lightweight, client-side web viewer for large EDF, BDF, and ASC EEG recordings with lazy disk reading, zero-phase filtering, and clinical montages.
EDF EEG Viewer

A lightweight, zero-dependency, client-side web viewer for large EDF, BDF, and ASC EEG recordings.

Built specifically for reviewing multi-hour recordings (2–10+ hours) directly in the browser without uploading sensitive clinical or research data to a server.

Key Features

100% Local & Private: All file parsing, signal processing, and rendering happen locally on your machine. No data ever leaves your computer.

Lazy Windowed Reading: Uses File.slice() to read only the visible time window from disk. Multi-gigabyte EDF files open instantaneously with minimal memory overhead.

Zero-Phase Filtering: Forward–backward (filtfilt) biquad filtering with odd-reflection edge padding to prevent phase distortion and edge ringing:

High-pass: Off, 0.1 Hz, 0.3 Hz, 0.5 Hz, 1 Hz, 5 Hz

Low-pass: Off, 15 Hz, 30 Hz, 40 Hz, 70 Hz

Notch: Off, 50 Hz, 60 Hz

Clinical Montages & Re-referencing:

Referential: As recorded, Common Average Reference, Linked Ears (A1+A2 / M1+M2)

Bipolar: Longitudinal (Double Banana), Transverse, and Adjacent Channels (supports standard 10–20 naming and T3/T4/T5/T6 aliases)

Calibrated Clinical Gain: Adjustable sensitivity in µV/mm (with standard clinical stops or custom numeric input), an Auto Gain button, and an on-canvas calibration scale bar.

Flexible Text (ASC) Import: Automatically detects delimiters, sampling rates, channel headers, and layouts (columns-as-channels or rows-as-channels) for .asc, .txt, .csv, and .tsv files, indexing large column-oriented text files for lazy reading.

Light & Dark Themes: Automatically adapts to system preferences with a manual theme toggle (◐).

Supported File Formats

Format

Extensions

Notes

EDF / EDF+

.edf, .rec

16-bit integer signals; skips annotation channels automatically

BDF / BDF+

.bdf

24-bit integer signals

ASCII / Text

.asc, .txt, .csv, .tsv

Interactive import dialog for units (nV, µV, mV, V), sampling rate, and layout

Quick Start & Hosting

Run Locally

Download index.html (or EDF_EEG_Viewer_V2.html).

Double-click the file to open it in any modern web browser (Chrome, Firefox, Edge, Safari).

Click Open EDF / ASC file or drag and drop a recording onto the window.

Host Live on GitHub Pages

Rename EDF_EEG_Viewer_V2.html to index.html in the root of this repository.

Go to your repository's Settings $\rightarrow$ Pages.

Under Build and deployment, select Deploy from a branch, choose your main branch and / (root) folder, and click Save.

Your viewer will be live at https://<your-username>.github.io/edf-eeg-viewer/.

Keyboard & Mouse Shortcuts

Action

Shortcut

Next / Previous Page

→ / ←

Increase / Decrease Sensitivity

↑ / ↓

Scroll Through Channels

Mouse Wheel over plot, or Page Down / Page Up

Jump to Timestamp

Type h:mm:ss, mm:ss, or seconds in the time box and press Enter

