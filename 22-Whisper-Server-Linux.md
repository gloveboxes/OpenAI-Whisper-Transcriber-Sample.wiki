# Linux (Ubuntu) with an NVidia GPU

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
