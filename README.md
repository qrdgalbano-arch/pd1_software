# QMMC Rehab Kiosk Prototype (branch `kiosk-prototype`)

Rule-based rehabilitation kiosk prototype. It uses a browser camera feed and MediaPipe pose tracking to guide Straight Leg Raise (SLR) and Prone Leg Flexion (PLF) exercises. It has no backend, database or ML classifier.

**Prototype status:** the ROM thresholds and the SLR summary rule are not clinically validated. Do not use them for diagnosis.

## Repository layout

    kiosk/prototype/            Web app (index.html, app.js, config.js, avatar3d.js, voice-clips.js, style.css, assets/)
    kiosk-station/kiosk/        Kiosk launcher and systemd files
        qmmc-kiosk-launch       Sets 1920x1080@60 on HDMI-A-1, then starts the app
        cage@.service           Base cage service unit
        cage@.service.d/        Drop-ins (zz-launcher.conf runs the launcher; debug.conf is for debugging)

The compiled `/opt/QMMCRehab/qmmc-rehab` executable is not in this repository.

## Option 1: Run in a browser (any PC)

Requirements: Python 3, Chrome or Edge, a webcam, and internet access (MediaPipe loads from the jsDelivr CDN).

    git clone -b kiosk-prototype https://github.com/qrdgalbano-arch/pd1_software.git
    cd pd1_software/kiosk/prototype
    python3 -m http.server 8000

Open http://localhost:8000/ and allow camera access.

Short demo: http://localhost:8000/?reps=2&rest=10 (2 reps per leg per set, 10 s rest).

If the landmark dots are not on the body, change "Pose view rotation" under the camera view (Auto / 0 / 90 / -90).

## Option 2: Run on the kiosk (Ubuntu, cage + Wayland)

Requirements: `cage`, `wlr-randr`, `speech-dispatcher`, the `qmmc-rehab` executable in `/opt/QMMCRehab/`, and a `kiosk` account that auto-logs in on tty1.

    sudo mkdir -p /opt/QMMCRehab/resources/content/prototype
    sudo cp -r kiosk/prototype/. /opt/QMMCRehab/resources/content/prototype/
    sudo install -m 755 kiosk-station/kiosk/qmmc-kiosk-launch /usr/local/bin/qmmc-kiosk-launch
    sudo mkdir -p /etc/systemd/system/cage@.service.d
    sudo cp kiosk-station/kiosk/cage@.service.d/zz-launcher.conf /etc/systemd/system/cage@.service.d/
    sudo systemctl daemon-reload
    sudo systemctl restart cage@tty1

Do not copy `debug.conf` into production unless you are debugging.

Check the service with:

    systemctl status cage@tty1
    journalctl -u cage@tty1 -b

## Workflow

Patient ID (7 digits) -> exercise list -> instructions -> Start Session -> target pose -> position check -> avatar mirrors patient -> choose leg -> reps counted when form is correct -> switch leg -> 3-minute rest -> set 2 -> summary.

## ROM summary rules (prototype, unvalidated)

- SLR: raw average above 65 deg is reported as "Within Normal Limits". 15 deg is added only to the summary average.
- PLF: threshold 132 deg.
- Labels are exactly "Within Normal Limits" and "Below Normal Limits".

Settings live in `kiosk/prototype/config.js`.

## Known limitations

- The moving leg can occlude the resting leg during PLF tracking.
- The older `kiosk/prototype/README.md` lists earlier thresholds (SLR 70 deg, PLF 135 deg). Treat `config.js` and the rules above as current.
