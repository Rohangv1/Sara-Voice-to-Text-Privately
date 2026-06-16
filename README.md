# Sara - Private Voice-to-Text for macOS

Sara is a privacy-first macOS dictation and global paste tool. It allows you to dictate text using a global hotkey, securely processes your voice locally or via a private backend, and automatically pastes the transcribed text into any active application window.

## Features

- **Global Hotkey Dictation**: Trigger voice dictation from anywhere on your Mac without switching contexts.
- **Privacy First**: Designed to keep your voice data private, processing transcriptions through a secure backend instead of sending it to public cloud APIs unencrypted.
- **Background Application**: Runs silently in the background as an `LSUIElement` application. It does not clutter your dock or take focus away from your work.
- **Cross-App Paste Integration**: Uses advanced macOS accessibility APIs to paste the transcription directly into the currently active window, mimicking a seamless Cmd+V command.
- **Dual Architecture**: Combines the native performance of Swift for macOS event handling with the flexibility of a Python backend for audio processing.

## Project Structure

This repository is organized into several components:

- **Project Sara/**: The core directory containing the application code.
  - `Sara-Frontend/`: A Swift-based macOS background app that registers global hotkeys, records audio, and handles simulating the paste mechanism.
  - `Sara-Backend/`: A Python-based server that receives recorded audio, processes it, and returns the transcribed text.
  - `launch_sara.sh`: A convenient shell script to start both the frontend and backend simultaneously.

*(Note: Additional directories such as `portfolio`, `promptly`, and `scapper tool` are included in this workspace as auxiliary projects.)*

## Prerequisites

Before installing Sara, ensure your system meets the following requirements:
- **macOS** (Intel or Apple Silicon)
- **Python 3.8+** installed
- **Xcode Command Line Tools** (for compiling the Swift frontend)
  - You can install this by running `xcode-select --install` in your terminal.
- **Accessibility Permissions**: The app requires permission to control your Mac in order to simulate the paste (Cmd+V) shortcut.

## How to Install

### 1. Clone the Repository

Clone this repository to your local machine:
```bash
git clone https://github.com/Rohangv1/Sara-Voice-to-Text-Privately.git
cd Sara-Voice-to-Text-Privately
cd "Project Sara"
```

### 2. Set up the Python Backend

The backend requires a Python virtual environment to manage dependencies securely.

```bash
cd Sara-Backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd ..
```

### 3. Build the Swift Frontend

Compile the macOS native components:

```bash
cd Sara-Frontend
./build.sh
cd ..
```

## Running the Application

To start both the frontend and backend together, use the provided launch script from within the `Project Sara` directory:

```bash
./launch_sara.sh
```

**Note on first run**: macOS may prompt you to grant Accessibility and Microphone permissions to the application (or your terminal emulator). Please grant these permissions in `System Settings > Privacy & Security` so that Sara can record audio and paste text.

## Usage Guide

1. Ensure the application is running (via `./launch_sara.sh`).
2. Navigate to any text field in any application (e.g., Notes, a web browser, or your IDE).
3. Press and hold the configured **global hotkey** to start recording.
4. Speak your dictation clearly.
5. Release the hotkey. The recorded audio will be sent to the backend, transcribed, and automatically pasted into your active application window.

## License

This project is licensed under the MIT License - see the `LICENSE` file in the `Project Sara` directory for more details.
