# Whisper transcriber server installation

The ideal and most performant configuration for running the OpenAI Whisper sample is with Windows with WSL 2 and an NVidia GPU or a Linux desktop system with an NVidia GPU.

You can also run the Whisper transcriber server on Windows, macOS, or Linux systems [without an NVidia GPU](#systems-without-an-nvidia-gpu). The performance will be slower but more than acceptable when using smaller Whisper models.

![](media/architecture.png)

## WSL with an NVida GPU

The recommended configuration for running the OpenAI Whisper sample on Windows is with WSL 2 and an NVidia GPU. This configuration is popular and provides the best performance.

Ideally, your system should have:

1. Windows 11 with WSL 2 and Ubuntu 20.04 LTS.
2. A modern CPU with 16 GB of RAM. Note, the OpenAI Whisper sample is not CPU intensive.
3. An NVidia GPU with 10 to 12 GB of VRAM. But you can run smaller Whisper models on GPUs with less VRAM.

### Install WSL 2

From limited testing, the OpenAI Whisper sample runs consistently faster on WSL 2. If you can't install WSL 2, you can run the sample in Windows, just skip the WSL 2 section.

1. Ensure you have installed the latest Windows NVidia drivers for your GPU. All GPU drivers are installed in Windows. WSL includes a GPU driver that allows WSL to access the GPU, so don't install the NVidia drivers in WSL.
2. Follow the instructions to [install WSL](https://learn.microsoft.com/en-us/windows/wsl/install). This sample was tested with Ubuntu 20.04 LTS.

### Install software dependencies

Follow these instructions to install the software dependencies for the Whisper transcriber server.

1. Open a WSL terminal.
1. Install the following:
   1. Update system: `sudo apt update && sudo apt upgrade`. Restart WSL if necessary, from PowerShell, run `wsl --shutdown`.
   2. Pip3 and FFmpeg: `sudo apt install python3-pip ffmpeg`
   3. OpenAI Whisper, Flask, Requests, and Chardet: `pip3 install openai-whisper flask requests chardet`
1. Install the CUDA (GPU) version of PyTorch.
   1. Uninstall the CPU version of PyTorch that was installed with the `openai-whisper` library. 
   
    ```bash  
    pip3 uninstall torch
    ```

   2. Install the CUDA version of PyTorch. At the time of writing, May 2023, I used PyTorch 11.7. See the [PyTorch website](https://pytorch.org/get-started/locally/) for instructions.

        ![](media/pytorch.png)

2. Test that CUDA/GPU is available to PyTorch. From a WSL terminal, run the following command. If CUDA is available, the command will return `True`.

    ```bash
    python3 -c "import torch; print(torch.cuda.is_available())"
    ```

### Start the Whisper Transcriber Service

1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
2. From a WSL terminal, clone the Whisper Transcriber Sample to the WSL filesystem.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```

3. Navigate to the `server` folder.
   
   ```bash
    cd OpenAI-Whisper-Transcriber-Sample/server
    ```

4. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.

    The following chart is taken from the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page and you can use it as a guide to the VRAM requirements for each model.

    ![](media/whisper_model_selection.png)

    ```bash
    python3 server.py
    ```

    ```bash
    python3 server.py --model large
    ```

## Linux (Ubuntu) with an NVidia GPU

The recommended configuration for running the OpenAI Whisper sample on Linux is:

1. An NVidia GPU with 10 to 12 GB of VRAM. But you can run smaller Whisper models on GPUs with less VRAM.
1. A modern CPU with 16 GB of RAM. With a GPU, the CPU is not heavily used, but you need enough RAM to run the OS and the Whisper Transcriber Service.

### Install the NVidia GPU Drivers

1. Install the NVidia GPU drivers. See the [NVidia website](https://www.nvidia.com/Download/index.aspx) for instructions.
1. Update the system: `sudo apt update && sudo apt upgrade`. Restart the system if necessary.
1. Install pip3 and FFmpeg: `sudo apt install python3-pip ffmpeg`
1. Install the required Python libraries: `sudo pip3 install openai-whisper flask requests chardet`

### Install the CUDA (GPU) version of PyTorch

1. Uninstall the CPU version of PyTorch that was installed with the `openai-whisper` library.
1. Install the CUDA version of PyTorch. At the time of writing, May 2023, I used PyTorch 11.7. See the [PyTorch website](https://pytorch.org/get-started/locally/) for instructions.

    ![](media/pytorch.png)

### Start the Whisper Transcriber Service

1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
1. Clone the Whisper Transcriber Sample to WSL.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```

1. Navigate to the `server` folder.
1. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.

    The following chart is taken from the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page and you can use as a guide to the VRAM requirements for each model.

    ![](media/whisper_model_selection.png)

    ```bash
    python3 server.py
    ```

    ```bash
    python3 server.py --model large
    ```

Make a note of the IP addresses and the port number the server starts on. For example:

```text
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5500
 * Running on http://192.168.1.83:5500
```

## Systems without an NVidia GPU

You can also run the Whisper Transcriber Service on systems without an NVidia GPU, it'll just be slower.

From limited testing, the multilingual and the English-only models for `tiny(.en)`, `small(.en)`, and `medium(.en)` models ran with acceptable performance on Windows 11 with a modern CPU and on a MacBook M2 Air with 16 GB of RAM.

### Install required Python libraries:

| Step | Windows | macOS  | Linux |
|:------|:---------:|:--------:|:-------:|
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