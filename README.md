# Desktop Notification – Python Utility

A small desktop reminder utility built with Python. It uses a Tkinter interface to collect a notification title, message and delay, then displays a desktop notification.

## Features
- Tkinter form for entering a title and message
- Delay input in minutes
- Desktop notification through Plyer

## Tools
- Python
- Tkinter
- Plyer
- Pillow

## Setup
Install the third-party dependencies:

```bash
pip install plyer pillow
```

Tkinter is included with many standard Python installations. On some Linux distributions it may need to be installed separately.

## Run
Keep the image and icon assets referenced by the script in the expected working directory, then run:

```bash
python notifierpy.py
```

## Current implementation notes
- The delay is entered in minutes.
- The script uses a blocking sleep after the window closes; a future improvement would be to use Tkinter's `after()` method so the interface remains responsive.
- Validate the delay as a positive number and handle invalid input before converting it.

## Learning outcomes
This project demonstrates basic Python scripting, GUI input handling, third-party package use and desktop notifications.
