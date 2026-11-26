# Installation

Use the hosted classroom without installing anything, download the Apple Silicon desktop app, or run the source locally on macOS or Linux. Every option uses a software-only CAN network with synthetic identifiers.

## Hosted classroom

Open [ecu-studio.anir0y.in](https://ecu-studio.anir0y.in) in a current desktop browser. Wait for **Lab connected**, then follow the [first-run walkthrough](https://github.com/anir0y/open-ecu-studio/wiki/Usage#first-run).

The hosted version includes the synthetic dynamics model, vehicle and body controls, vulnerable/protected receiver exercise, CAN/CAN-FD analyzer, DBC workbench and worksheet downloads. STM32/Unicorn firmware rehosting is a desktop or local-only feature because native firmware emulation cannot run inside a standard Cloudflare Worker.

The custom hostname is designed to sit behind Cloudflare Access using the plain **Google** identity provider, with an **External** Google OAuth audience so any Google account can sign in. The direct `workers.dev` hostname and preview URLs are disabled, and separate Worker rate limits protect simulation polling and control actions. Keep the Google OAuth client secret only in Google Cloud and Cloudflare Zero Trust; never add it to the repository or `wrangler.jsonc`.

For administrators: use the Access team domain as the OAuth client's authorized JavaScript origin and `<team-domain>/cdn-cgi/access/callback` as its redirect URI. Add the Google identity provider in Cloudflare Zero Trust, test it, then create a self-hosted Access application for `ecu-studio.anir0y.in` with an Allow policy whose Include rule is that Google login method. After activation, verify a personal Gmail login and the app's **Sign out** link in a private browser window.

## Apple Silicon desktop app

The packaged release is for Apple Silicon Macs (M1 or newer). It contains the interface, private local backend and reference firmware; Python and Node.js are not required to run the downloaded app.

### Install from the DMG

1. Download [Open-ECU-Studio-0.4.1-arm64.dmg](https://github.com/anir0y/open-ecu-studio/releases/download/v0.4.1/Open-ECU-Studio-0.4.1-arm64.dmg).
2. Open the downloaded disk image.
3. Drag **Open ECU Studio** onto the **Applications** shortcut.
4. Eject the **Open ECU Studio 0.4.1** disk image.
5. Open **Applications**, then launch **Open ECU Studio**.

### Install the app ZIP

Download [Open-ECU-Studio-0.4.1-macOS-arm64.zip](https://github.com/anir0y/open-ecu-studio/releases/download/v0.4.1/Open-ECU-Studio-0.4.1-macOS-arm64.zip), open it, and move `Open ECU Studio.app` into Applications. The ZIP preserves the macOS resource metadata and ad-hoc signature.

### First launch and Gatekeeper

The v0.4.1 app is fully ad-hoc signed, but it is not Apple Developer ID signed or notarized. macOS may identify it as an unknown developer after download.

1. In Finder, Control-click **Open ECU Studio** and select **Open**.
2. If macOS still blocks it, open **System Settings → Privacy & Security**.
3. Find the Open ECU Studio message and select **Open Anyway**.
4. Confirm **Open** when macOS asks again.

Do not disable Gatekeeper globally. The release page publishes SHA-256 checksums for both files. [Review the release and checksums](https://github.com/anir0y/open-ecu-studio/releases/tag/v0.4.1)

When the app starts, it launches a private backend on `127.0.0.1` and opens the classroom. It uses Screen 2 when a second display is connected and the primary display otherwise. Continue with [First run](https://github.com/anir0y/open-ecu-studio/wiki/Usage#first-run).

## Run from source

Clone this repository using GitHub’s **Code** button and open a terminal in the directory containing `pyproject.toml`. Run the commands below from that directory.

### Local browser app

Install Python 3.11 or later, Node.js 22.12 or later in the 22.x line, and pnpm 12. The development Mac used Python 3.14.8, Node.js 22.22.2 and pnpm 12.15.0.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[ui,test]'
pnpm --dir ui install --frozen-lockfile
pnpm --dir ui build
.venv/bin/ecu-can-ui --interface virtual --channel studio --host 127.0.0.1 --port 8765
```

Open the local console. When **Lab connected** appears, select **Dynamics model** and **Start simulation**. The bus rate should rise above zero. Press **Ctrl+C** in the terminal to stop the server. [Open the local console](http://127.0.0.1:8765)

To start it another day, run the last command again. If the browser reports that the UI is missing, run the frontend build command and restart the server. If the port is busy, choose another port with `--port` and use that port in the browser.

### STM32 reference image

The **STM32 reference ECU** option loads `firmware/reference_ecu/build/reference_ecu.elf`. If the image is missing, or you have edited its C source, install GNU Make and the GNU Arm embedded toolchain (including `arm-none-eabi-gcc`). Compile the image with the project Makefile.

```sh
make -C firmware/reference_ecu
```

The browser and desktop apps run this image in Unicorn when using the in-memory bus. Run the firmware build before packaging a desktop app or Docker image from a checkout without the ELF.

### Build the Apple Silicon desktop package

After installing the tools above and running `pnpm --dir ui install --frozen-lockfile`, build and open the app.

```sh
pnpm --dir ui desktop:package
open "outputs/desktop/mac-arm64/Open ECU Studio.app"
```

The command creates `outputs/desktop/Open-ECU-Studio-0.4.1-arm64.dmg` and the unpacked app under `outputs/desktop/mac-arm64/`. The local build is ad-hoc signed unless a valid Apple Developer identity and notarization credentials are configured.

## Docker command-line demo

The Dockerfile builds the Python demo and tests. Start Docker, then build the image from the repository directory.

```sh
docker build -t open-ecu-studio:local .
docker run --rm open-ecu-studio:local
docker run --rm open-ecu-studio:local pytest
```

The default command prints the results of a short virtual-bus run. The container uses the in-memory bus and needs no device passthrough.

## Optional Linux virtual CAN interface

Use this route in a Linux VM when you want to observe the lab from a second process with SocketCAN tools. Complete the browser setup inside the VM. Use a kernel with the `vcan` module and install `iproute2`, `kmod` and `can-utils`. In a fresh VM, create the virtual interface and start the console.

```sh
./scripts/setup_vcan.sh vcan0
.venv/bin/ecu-can-ui --interface socketcan --channel vcan0 --host 127.0.0.1 --port 8765
```

Open the console in the VM and start **Dynamics model**. In a second VM terminal, `candump vcan0` displays the frames. For **STM32 reference ECU** over SocketCAN, also install Renode and build the reference image. The backend looks for `/opt/renode/renode`. Set `RENODE_PATH` to the executable before starting the server if you installed it elsewhere.
