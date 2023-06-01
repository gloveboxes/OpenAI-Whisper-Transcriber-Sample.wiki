# Whisper transcriber server installation

The ideal and most performant configuration for running the OpenAI Whisper sample is with Windows with WSL 2 and an NVidia GPU or a Linux desktop system with an NVidia GPU.

You can also run the Whisper transcriber server on Windows, macOS, or Linux systems [without an NVidia GPU](#systems-without-an-nvidia-gpu). The performance will be slower but more than acceptable when using smaller Whisper models.

![](media/architecture.png)




## Systems without an NVidia GPU

You can also run the Whisper Transcriber Service on systems without an NVidia GPU, it'll just be slower.

From limited testing, the multilingual and the English-only models for `tiny(.en)`, `small(.en)`, and `medium(.en)` models ran with acceptable performance on Windows 11 with a modern CPU and on a MacBook M2 Air with 16 GB of RAM.

### Install required Python libraries:

| Step | Windows | macOS  | Linux |
|:------|---------|--------|-------|
| 1 | Ubuntu ships with Python, but you will need to install pip3 `sudo apt install python3-pip`  | macOS ships with Python 3.9.6. | Ubuntu ships with Python, but you will need to install pip3 `sudo apt install python3-pip`       |
| 2| Install the required Python libraries: `pip3 install openai-whisper flask requests chardet`                        | Install the required Python libraries: `pip3 install openai-whisper flask requests chardet` | Install the required Python libraries: `sudo pip3 install openai-whisper flask requests chardet` |
| 3 | Download the [latest release](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl.zip) from [FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases). Unzip the downloaded FFmpeg file and move to your preferred app folder. From `System Properties`, select `Environment Variables`, and add the path to the FFmpeg bin folder to the path. Close existing `Terminal` windows and open a new `Terminal` window to load the updated environment path. | Install [Homebrew](https://docs.brew.sh/Installation). Install FFmpeg: `brew install ffmpeg`. | Install FFmpeg: `sudo apt install ffmpeg`. |
| 4 | Run the following command to test the installation of FFmpeg. `ffmpeg -version` | Run the following command to test the installation of FFmpeg. `ffmpeg -version` | Run the following command to test the installation of FFmpeg. `ffmpeg -version` |

### Install FFmpeg on Windows

1. You can download the [latest release](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl.zip) from [FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases).
1. Unzip the downloaded FFmpeg file and move to your preferred app folder.
1. From `System Properties`, select `Environment Variables`, and add the path to the FFmpeg bin folder to the path.
1. Close existing `Terminal` windows and open a new `Terminal` window to load the updated environment path. Run the following command to test the installation of FFmpeg.

    ```bash
    ffmpeg -version
    ```

### Install FFmpeg on macOS

1. Install [Homebrew](https://docs.brew.sh/Installation).
1. Install FFmpeg: `brew install ffmpeg`.

### Install FFmpeg on Linux

1. Install FFmpeg: `sudo apt install ffmpeg`.

### Start the Whisper Transcriber Service

1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
1. Clone the Whisper Transcriber Sample to WSL.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```

1. Navigate to the `server` folder.
1. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.

    ```bash
    python3 server.py --model small
    ```

## Next deploy the Whisper client

[Deploy the Whisper client](Whisper-Client-Setup)