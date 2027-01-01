# R4 Pocket

A pocket multitool for the Arduino UNO R4 WiFi, with an Android app to control and update it.

- `app/` has the Android app (Android 12 or newer).
- `updates/` has the board's versions as `.ota` files. The app finds, checks and installs them.
- `R4Pocket.txt` has the whole Arduino sketch. Each part starts with its file name.
- `updates.txt` is the signed list the app reads. Changing it by hand makes the app ignore it.

## First time

1. Make a sketch folder named `R4Pocket` and save each part of `R4Pocket.txt` there under its own name.
2. Put your Wi-Fi in `arduino_secrets.h` and upload the sketch over USB.
3. Install the app and tap **Find my board**. Join pins 5 and 8 with a jumper wire when it asks.

After that, updates go over Wi-Fi from the app.

## If the board stops working

Plug it into the phone with a USB-C data cable and tap **Recover** in the app. It writes R4 Pocket again. Every phone has to pair again afterwards.
