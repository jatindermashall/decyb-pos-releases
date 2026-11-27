# Decyb POS releases

Windows installers and update files for Decyb POS and the brand apps built from it. Installed apps update themselves from here, so nothing needs to be downloaded by hand after the first install.

## Apps

| App           | For                                    | Installer                       | Updates from    |
| ------------- | -------------------------------------- | ------------------------------- | --------------- |
| **Decyb POS** | Every restaurant on Decyb              | `Decyb-POS-Setup-<version>.exe` | `latest.yml`    |
| **Gurh Chai** | Gurh Chai counters (own name and icon) | `Gurh-Chai-Setup-<version>.exe` | `gurh-chai.yml` |

Download the installer from the [latest release](https://github.com/jatindermashall/decyb-pos-releases/releases/latest). Current version: **1.13.0**.

- [Decyb-POS-Setup-1.13.0.exe](https://github.com/jatindermashall/decyb-pos-releases/releases/download/v1.13.0/Decyb-POS-Setup-1.13.0.exe)
- [Gurh-Chai-Setup-1.13.0.exe](https://github.com/jatindermashall/decyb-pos-releases/releases/download/v1.13.0/Gurh-Chai-Setup-1.13.0.exe)

## Installing

1. Run the installer. The apps are not code-signed yet, so Windows shows a blue box once: choose **More info → Run anyway**.
2. Sign in with your Decyb login (the same email and password as on the website).
3. Choose the receipt printer under **Printers** (`Ctrl` + `,`).

Each app keeps its own settings, so a counter moving from Decyb POS to its brand's app chooses its printer again. The two can stay installed side by side.

## Updates

Each app reads only its own update file, so a brand's counters never receive the Decyb POS installer or another brand's, and the other way round. A new version downloads quietly; the app asks to restart, or installs itself the next time it is closed.

This repository is filled by CI from the main branch of the Decyb app; files here are not edited by hand.
