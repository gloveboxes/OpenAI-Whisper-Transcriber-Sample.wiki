# The Whisper GUI app

The Whisper GUI app provides a richer experience and allows you to transcribe pre-recorded audio files and audio recorded from your microphone.

If you are running the Whisper Transcriber Service on WSL and you want to run the Whisper GUI app on a different computer, then you need to run the [proxy app](33-Whisper-Proxy-App) on the same computer as the Whisper service. The proxy is required as the Whisper Transcriber Service REST API is not accessible from outside the Windows WSL environment. The proxy app will forward the REST API calls to the Whisper Transcriber Service.

![](media/openai_whisper_gui.png)

## Install the GUI client perquisites

1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
1. From a command prompt, clone the Whisper Transcriber Service Sample repository.

   ```bash
   git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
   ```

1. Navigate to the `client` folder.

   ```bash
   cd OpenAI-Whisper-Transcriber-Sample/client
   ```

1. Install the required libraries for your operating system.

| Windows                                                                                                            | macOS                                                                                       | Linux                                                                                            |
|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Install the latest version of [Python](https://www.python.org/downloads/). At the time of writing, version 3.11.3. | macOS ships with Python 3.9.6.                                                              | Ubuntu ships with Python, but you will need to install pip3: `sudo apt install python3-pip`       |
| Install the required Python libraries: `pip3 install -r requirements.txt`                        | Install the required Python libraries: `pip3 install -r requirements.txt`  | Install the required Python libraries: `pip3 install -r requirements.txt`  |
| | Install Tkinker: `brew install python-tk` | Install Tkinker: `sudo apt-get install python3-tk` |
| | Install PyAudio: `brew install portaudio` |  |

## Start the Whisper app

To start the Whisper GUI app, run the following command from the `client` folder.

```bash
python3 whisper_gui.py
```

## Using the Whisper GUI app

1. The Whisper server endpoint defaults to `localhost`. If you are connecting to the remote Whisper server then enter the IP address or hostname of the remote server.
2. If you wish to transcribe a pre-recorded audio file, select `Audio folder` to choose the folder containing your audio files, then from the dropdown list, select the audio file to be transcribed, then select `Transcribe`. The audio file will be sent to the Whisper Transcriber Service and the transcription will be displayed in the `Transcription` text box.
3. If you wish to transcribe audio from your microphone, select `Microphone`, then record your audio. When done, select `Stop recording` and the audio will be sent to the Whisper Transcriber Service and the transcription will be displayed in the `Transcription` text box.

## Finished

Congratulations! You have successfully installed and tested the Whisper Transcriber Service Sample 🎉