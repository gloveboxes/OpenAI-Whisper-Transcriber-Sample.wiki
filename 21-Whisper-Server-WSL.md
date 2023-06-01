# WSL with an NVida GPU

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