# Windows WSL 2 with an NVidia GPU

The recommended configuration for running the OpenAI Whisper sample on Windows is with WSL 2 and an NVidia GPU. This configuration is popular and provides the best performance. The OpenAI Whisper speech to text transcription runs consistently faster on WSL 2 than natively on Windows.

Ideally, your system should have:

1. Windows 11 with WSL 2 and Ubuntu 20.04 LTS.
2. A modern CPU with 16 GB of RAM.
3. An NVidia GPU with 10 to 12 GB of VRAM. But you can run smaller Whisper models on GPUs with less VRAM.

## Update the NVidia drivers

Ensure the NVidia drivers are up to date. The NVidia drivers are installed in Windows. WSL includes a GPU driver that allows WSL to access the GPU, so don't install the NVidia drivers in WSL.

## Install WSL 2

1. Follow the instructions to [install WSL](https://learn.microsoft.com/en-us/windows/wsl/install).
2. This sample was tested with Ubuntu 20.04 LTS running in WSL 2. You can download Ubuntu 20.04 LTS from the [Microsoft Store](https://apps.microsoft.com/store/detail/ubuntu-2004/9N6SVWS3RX71).

## Install software dependencies

1. Update the Ubuntu system.
   1. From a WSL terminal.
   2. RUn `sudo apt update && sudo apt upgrade`.
   3. Restart WSL if necessary, from PowerShell, run `wsl --shutdown`.
2. Install `FFmpeg` and `pip3`
   1. From a WSL terminal.
   2. Install FFmpeg and pip3. Run `sudo apt install ffmpeg python3-pip`
   3. Test FFmpeg. Run `ffmpeg -version`. The command should return the FFmpeg version.
3. Install the required Python libraries.
   1. From a WSL terminal.
   2. Install the required Python libraries. Run `pip3 install openai-whisper flask requests chardet`
4. Test that CUDA/GPU is available to PyTorch.
   1. From a WSL terminal.
   2. Run the following command, if CUDA is available, the command will return `True`.

    ```bash
    python3 -c "import torch; print(torch.cuda.is_available())"
    ```

## Start the Whisper Transcriber Service

1. From a WSL terminal.
1. Clone the Whisper Transcriber Sample to your preferred repo folder.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```

1. Navigate to the `server` folder.

   ```bash
    cd OpenAI-Whisper-Transcriber-Sample/server
    ```

1. Run the following command to start the Whisper Transcriber Service. The model defaults to running the `medium` Whisper model. You can change the model using the `--model` or `-m` parameter.

1. Review the following chart is taken from the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page and select the model that will fit in the VRAM of your GPU. At the time of writing, Whisper multilingual models include `tiny`, `small`, `medium`, and `large`, and English-only models include `tiny.en`, `small.en`, and `medium.en`.
   ![](media/whisper_model_selection.png)
1. Update the `server/config.json` file to set your desired Whisper model. For example, to use the `medium` model, set the `model` property to `medium`.

    ```json
    { "model": "medium.en" }
    ```
1. Start the Whisper Transcriber Service.

    ```bash
    gunicorn --bind 0.0.0.0:5500 wsgi:app
    ```

1. Check the Whisper Transcriber Service starts correctly. You should see output similar to the following.

    ```text
   [2023-06-04 18:53:46.194411] Whisper API Key: 17ce01e9-ac65-49c8-9cc9-18d8deb78197
   [2023-06-04 18:53:50.375244] Model: medium loaded.
   [2023-06-04 18:53:50.375565] Ready to transcribe audio files.
    ```

1. The `Whisper API Key` will be also be displayed. Save the `Whisper API Key` somewhere safe, you'll need the key to configure the Whisper client.

    ```text
    Whisper API Key: <key>
    ```

<!-- 4. Install the CUDA (GPU) version of PyTorch.
   1. Uninstall the CPU version of PyTorch that was installed with the `openai-whisper` library.

    ```bash
    pip3 uninstall torch
    ```

   2. Install the CUDA version of PyTorch. At the time of writing, May 2023, I used PyTorch 11.7. See the [PyTorch website](https://pytorch.org/get-started/locally/) for instructions.

        ![](media/pytorch.png) -->


## Next steps

[Deploy the Whisper client](30-Whisper-Client-Setup)
