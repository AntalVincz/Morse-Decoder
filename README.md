# Morse Decoder 1.2.0

Morse Decoder is a free, offline Windows application that decodes Morse (CW) from a live audio input or a WAV/OGG recording. It shows the incoming and filtered signals while you tune the decoder and displays the decoded text as it arrives.

![Morse Decoder 1.2.0 showing the Hungarian interface, oscilloscope, spectrum display, and decoded text](docs/morse-decoder-screenshot.png)

## Download and run

1. Download **MorseDekodolo-1.2-Windows-x64.zip** from the **Releases** section.
2. Extract the entire ZIP and run **MorseDekodolo.exe**. Keep the `_internal` folder beside the executable. The packaged version runs without a separate Python installation.
3. For the English interface, choose **Nyelv → English**. The application remembers your choice.

Open **Help → User guide** or press **F1** for instructions in the selected language. A detailed [Hungarian guide](README_HU.md) and an [English guide](HELP_EN.txt) are also available in this repository.

## Quick start

- **Try the decoder.** Click **Start test signal**. With the default settings, the expected output is **CQ CQ DE HA5ABC SOS 123**.
- **Decode a recording.** In **Audio source**, click **Open WAV / OGG**, select a recording, and click **Decode file**. Enable **Decode file as fast as possible** to process the file without waiting for its original playback timing.
- **Decode live audio.** In **Audio source**, select a microphone, line input, or virtual audio cable, then click **Start live reception**.
- **Save the result.** Use **Copy** to put the decoded text on the clipboard, or **Save text…** (Ctrl+S) to save a UTF-8 text file.

The default tuning is **800 Hz** center frequency, **200 Hz** bandwidth, **20 WPM**, and **−42 dBFS** squelch. Set the center frequency and initial speed to match the signal. AFC can follow a stable tone within the selected passband. On the spectrum display, blue shows the audio input and green shows the filtered signal.

## Run from source

Use 64-bit Python 3.13 with Tcl/Tk support. From the repository folder, run these commands in PowerShell.

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe morse_app.py
```

The repository includes [WAV](examples/morse_800Hz.wav) and [OGG](examples/morse_800Hz.ogg) samples. To decode the WAV sample from the command line, run:

```powershell
.venv\Scripts\python.exe morse_app.py --decode examples\morse_800Hz.wav --output decoded.txt
```

To build the Windows executable, run [build_windows.bat](build_windows.bat). It installs the build dependencies, runs the tests, collects the licenses, and creates the distributable folder at `dist/MorseDekodolo`.

## License and credits

Created by **Antal Vincz M0GLU**. The application's source code is available under the [MIT License](LICENSE.txt). See the [third-party notices](THIRD_PARTY_EN.md) and [license files](licenses/) for the bundled components.

