# AutoRun script 🔑

A simple Python script that runs automatically when a USB key is plugged in (via autorun and an exe): it opens Notepad and types out a message to make the victim think they've been "hacked".

## How it works

1. Opens `notepad.exe`
2. Waits 2 seconds
3. Automatically types the message "tu tes fais hack"

## Explanation

os.system is the command which lauch the selected application (in our case it's our case notepad.exe).
time.sleep(2) is like a delay command. We use it in this case to be sure that the notepad was lauched.
pyautogui.write() thanks to the pyautogui library we can make a lot command (moveTo,press,hotkey,write). So I use the command write (in the notepad) to make my script powerless).

To trigger it automatically via USB, link the script to an `autorun.inf` file on the key.

## Warning

This project itself is harmless — no data is collected or damaged, it's just a simple script to prevent peaople from usb. However, the same autorun mechanism could be used with different scripts to deliver far more dangerous payloads: damaging the system, stealing personal data, installing a RAT (Remote Access Trojan), or other malicious software. This repository is for educational/prank purposes only, on devices you own or with the explicit consent of the person involved. Misusing this technique against someone else's device without consent is illegal in most jurisdictions.
