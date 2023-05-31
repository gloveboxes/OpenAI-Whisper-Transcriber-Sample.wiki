# Windows installation

The recommended configuration for running the OpenAI Whisper sample on Windows is:

1. An NVidia GPU with 10 to 12 GB of VRAM. But you can run smaller Whisper models on GPUs with less VRAM.
2. Windows 11 with WSL 2 and Ubuntu 20.04 LTS.

## Installing Windows Subsystem for Linux (WSL)

From limited testing, the OpenAI Whisper sample runs consistently faster on WSL 2.

1. Ensure you have installed the latest Windows NVidia drivers for your GPU. All GPU drivers are installed in Windows. WSL includes a GPU driver that allows WSL to access the GPU, so don't install the NVidia drivers in WSL.
2. Follow the instructions to [install WSL](https://learn.microsoft.com/en-us/windows/wsl/install). This sample was tested with Ubuntu 20.04 LTS.

## Installing on a system with an NVidia GPU

Follow these instructions to install the Whisper Service on WSL.

1. Open a WSL terminal.
2. Install the following:
   1. Update system: `sudo apt update && sudo apt upgrade`. Restart WSL if necessary, from PowerShell, run `wsl --shutdown`.
   2. Pip3 and FFmpeg: `sudo apt install python3-pip ffmpeg`
   3. OpenAI Whisper, Flask, Requests, and Chardet: `pip3 install openai-whisper flask requests chardet`
3. Install the CUDA (GPU) version of PyTorch.
   1. Uninstall the CPU version of PyTorch that was installed with the `openai-whisper` library.
   2. Install the CUDA version of PyTorch. At the time of writing, May 2023, I used PyTorch 11.7. See the [PyTorch website](https://pytorch.org/get-started/locally/) for instructions.

        ![](media/pytorch.png)

## Run the Whisper Transcriber Service on WSL

1. Clone the Whisper Transcriber Sample to WSL.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```

2. Navigate to the `server` folder.
3. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.

    The following chart is taken from the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page and you can use as a guide to the VRAM requirements for each model.

    ![](media/whisper_model_selection.png)

    ```bash
    python3 server.py
    ```

    ```bash
    python3 server.py --model large
    ```

## Installing on a system without an NVidia GPU

You can also run the Whisper Transcriber Service in Windows or macOS without an NVidia GPU, it'll just be slower.

From limited testing, the `tiny`, `small`, and `medium` models ran with acceptable performance on Windows and a MacBook M2 Air with 24 GB of RAM, but 16 GB of RAM would be fine.

### Installing the Whisper Transcriber Service in Windows

Install Python and FFmpeg.

| Windows                                                                                    | macOS                                                                                      |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Install the latest version of Python. At the time of writing, version 3.11.3.              | At the time of writing, macOS Ventura ships with Python 3.9.6                              |
| Install the required Python libraries `pip3 install openai-whisper flask requests chardet` | Install the required Python libraries `pip3 install openai-whisper flask requests chardet` |


### Install FFmpeg on Windows

1. You can download the [latest release](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl.zip) from [FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases).
2. Unzip the downloaded FFmpeg file, move to your preferred app folder.
3. From `System Properties`, select `Environment Variables`, and add the path to the FFmpeg bin folder to the path.
4. Close existing `Terminal` windows, open a new `Terminal` window to load the updated environment path. Run the following command to test the installation of FFmpeg.

    ```bash
    ffmpeg -version
    ```

### Install FFmpeg on macOS

1. Install [Homebrew](https://docs.brew.sh/Installation).
2. Install FFmpeg: `brew install ffmpeg`.
