# Ubuntu with an NVidia GPU

The recommended configuration for running the OpenAI Whisper sample on Ubuntu is:

1. The Whisper Transcriber Service was tested on Ubuntu 20.04 LTS.
1. An NVidia GPU with 10 to 12 GB of VRAM. But you can run smaller Whisper models on GPUs with less VRAM.
1. A modern CPU with 16 GB of RAM. With a GPU, the CPU is not heavily used, but you need enough RAM to run the OS and the Whisper Transcriber Service.

### Install the NVidia GPU Drivers

1. Install the NVidia GPU drivers. See the [NVidia website](https://www.nvidia.com/Download/index.aspx) for instructions.

## Install Ubuntu prerequisites

1. Ensure the Ubuntu system is up to date.
   1. Open a terminal window.
   2. Run `sudo apt update && sudo apt upgrade`.
   3. Restart if necessary.
2. Install `FFmpeg` and `pip3`
   1. Open a terminal window.
   2. Install FFmpeg and pip3. Run `sudo apt install ffmpeg python3-pip`
   3. Test FFmpeg. Run `ffmpeg -version`, the command should return the FFmpeg version.
3. Install the required Python libraries.
   1. From a terminal window.
   2. Install the required Python libraries. Run `pip3 install openai-whisper flask requests chardet`
4. Test that CUDA/GPU is available to PyTorch.
   1. From a WSL terminal.
   2. Run the following command, if CUDA is available, the command will return `True`.
    ```bash
    python3 -c "import torch; print(torch.cuda.is_available())"
    ```

## Start the Whisper Transcriber Service

1. From a WSL terminal.
2. Clone the Whisper Transcriber Sample to your preferred repo folder.
    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```
3. Navigate to the `server` folder.
   ```bash
    cd OpenAI-Whisper-Transcriber-Sample/server
    ```
4. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.
1. Review the following chart is taken from the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page and select the model that will fit in the VRAM of your GPU. At the time of writing, Whisper multilingual models include `tiny`, `small`, `medium`, and `large`, and English-only models include `tiny.en`, `small.en`, and `medium.en`.
   ![](media/whisper_model_selection.png)
2. Start the Whisper Transcriber Service specifying the model using the `--model` or `-m` parameter.
    ```bash
    python3 server.py --model medium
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
