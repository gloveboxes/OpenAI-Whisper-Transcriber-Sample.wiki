# Systems without an NVidia GPU

The Whisper Transcriber Service runs on Windows, macOS, and Linux systems without an NVidia GPU, it'll just run slower as the Whisper model run on the CPU.

From limited testing, the multilingual and the English-only OpenAI Whisper models for `tiny(.en)`, `small(.en)`, and `medium(.en)` models ran with acceptable performance on Windows 11 with a modern CPU and on a MacBook M2 Air with 16 GB of RAM.

## Install system dependencies

Follow the instructions for your operating system.

### Install Windows 11 dependencies

1. Install the latest version of [Python 3](https://www.python.org/downloads/). At the time of writing, June 2023, Python 3.11.3.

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

1. Install `FFmpeg`
   1. Open a terminal window.
   1. Install [Homebrew](https://docs.brew.sh/Installation).
   1. Install FFmpeg. Run `brew install ffmpeg`.

2. From a terminal window, install the required Python libraries.

    ```bash
    pip3 install openai-whisper flask requests chardet
    ```

### Install Ubuntu dependencies

1. Install `FFmpeg` and `pip3`
   1. Open a terminal window.
   2. Install FFmpeg and pip3. Run `sudo apt install ffmpeg python3-pip`

2. Install the required Python libraries.
   1. From a terminal window.
   2. Install the required Python libraries. Run `pip3 install openai-whisper flask requests chardet`


## Run the Whisper Transcriber Server

1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
1. From a `Terminal` window, clone the Whisper Transcriber Sample to your preferred repo folder.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```
1. Navigate to the `server` folder.

    ```bash
    cd OpenAI-Whisper-Transcriber-Sample/server
    ```

2. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.

    At the time of writing, Whisper multilingual models include `tiny`, `small`, `medium`, and `large`, and English-only models include `tiny.en`, `small.en`, and `medium.en`.

    On Windows run the following command to load the `small` multilingual model:

    ```powershell
    python server.py --model small
    ```

    On macOS or Ubuntu run the following command to load the `small` multilingual model:

    ```bash
    python3 server.py --model small
    ```

3. Check the Whisper Transcriber Service starts correctly and displays the following message.

    ```text
    * Running on all addresses (0.0.0.0)
    * Running on http://127.0.0.1:5500
    * Running on http://192.168.1.83:5500
    ```

4. The `Whisper API Key` will be also be displayed. Save the `Whisper API Key` somewhere safe, you'll need the key to configure the Whisper client.

    ```text
    Whisper API Key: <key>
    ```

## Next steps

[Deploy the Whisper client](30-Whisper-Client-Setup)
