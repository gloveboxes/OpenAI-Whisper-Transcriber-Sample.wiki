# The Whisper GUI app

Using Whisper GUI app, you can transcribe pre-recorded audio files and audio recorded from your microphone.

> Note, If you are running the Whisper Transcriber Service on WSL and you want to run the Whisper GUI app on a different computer, then you need to run the [proxy app](33-Whisper-Proxy-App) on the same computer running the Whisper service. The proxy is required as the Whisper Transcriber Service REST API is not accessible from outside the Windows WSL environment. The proxy app will forward the REST API calls to the Whisper Transcriber Service.

![](media/openai_whisper_gui.png)

## Install system dependencies

Follow the instructions for your operating system.

### Install Windows 11 dependencies

1. Install the latest version of [Python 3](https://www.python.org/downloads/). At the time of writing, June 2023, I used Python 3.11.3.
2. Install `FFmpeg`.
   1. You can download the [latest release](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl.zip) from [FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases).
   1. Unzip the downloaded FFmpeg file and move to your preferred app folder.
   1. From `System Properties`, select `Environment Variables`, and add the path to the FFmpeg bin folder to the path.
   1. Test FFmpeg. From a new terminal window, run `ffmpeg -version`.
3. From a terminal window, install the required Python libraries.
    ```bash
    pip install openai-whisper flask requests chardet
    ```

### Install macOS dependencies

1. Install `FFmpeg`, `Tkinker`, and `portaudio`.
   1. Open a terminal window.
   2. Install [Homebrew](https://docs.brew.sh/Installation).
   3. Install Tkinker. Run `brew install python-tk`.
   4. Install PortAudio. Run `brew install portaudio`
   5. Install FFmpeg. Run `brew install ffmpeg`.
2. From a terminal window, install the required Python libraries.
    ```bash
    pip3 install openai-whisper flask requests chardet
    ```

### Install Ubuntu dependencies

1. Install `FFmpeg`, `pip3`, and Tkinker.
   1. Open a terminal window.
   2. Install FFmpeg and pip3. Run `sudo apt install ffmpeg python3-pip python3-tk`
2. Install the required Python libraries.
   1. From a terminal window.
   2. Install the required Python libraries. Run `pip3 install openai-whisper flask requests chardet`


## Install the required Python libraries

1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
1. From a `Terminal` window, clone the Whisper Transcriber Sample to your preferred repo folder.
    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```
2. Navigate to the `client` folder.
   ```bash
   cd OpenAI-Whisper-Transcriber-Sample/client
   ```
3. Install the required libraries.

   On windows:

   ```powershell
   pip install -r requirements.txt
   ```

   On macOS and Linux:

   ```bash
   pip3 install -r requirements.txt
   ```

## Start the Whisper app

To start the Whisper GUI app, run the following command from the `client` folder.

On Windows:

```powershell
python whisper_gui.py
```

On macOS and Linux:

```bash
python3 whisper_gui.py
```

## Using the Whisper GUI app

1. The Whisper server endpoint defaults to `localhost`. If you are connecting to the remote Whisper server then enter the IP address or hostname of the remote server.
2. If you wish to transcribe a pre-recorded audio file, select `Audio folder` to choose the folder containing your audio files, then from the dropdown list, select the audio file to be transcribed, then select `Transcribe`. The audio file will be sent to the Whisper Transcriber Service and the transcription will be displayed in the `Transcription` text box.
3. If you wish to transcribe audio from your microphone, select `Microphone`, then record your audio. When done, select `Stop recording` and the audio will be sent to the Whisper Transcriber Service and the transcription will be displayed in the `Transcription` text box.

## Finished

Congratulations! You have successfully installed and run the Whisper Transcriber Service Sample 🎉