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
   2. Run
        ```bash
        sudo apt update && sudo apt upgrade
        ```
   3. Restart if necessary.
2. Install `FFmpeg` and `pip3`
   1. Open a terminal window.
   2. Install FFmpeg and pip3. Run
        ```bash
        sudo apt install ffmpeg python3-pip
        ```
   3. Test FFmpeg. Run `ffmpeg -version`, the command should return the FFmpeg version.


## Start the Whisper Transcriber Service

1. From a WSL terminal.
1. Clone the Whisper Transcriber Sample to your preferred repo folder.

    ```bash
    git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
    ```

2. Navigate to the `server` folder.

    ```bash
    cd OpenAI-Whisper-Transcriber-Sample/server
    ```

3. Install the required Python libraries.
   1. From a terminal window.
   2. Install the required Python libraries. Run

        ```bash
        pip3 install -r requirements.txt
        ```

4. Test that CUDA/GPU is available to PyTorch.
   1. From a WSL terminal.
   2. Run the following command, if CUDA is available, the command will return `True`.

        ```bash
        python3 -c "import torch; print(torch.cuda.is_available())"
        ```

5. Review the following chart is taken from the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page and select the model that will fit in the VRAM of your GPU. At the time of writing, Whisper multilingual models include `tiny`, `small`, `medium`, and `large`, and English-only models include `tiny.en`, `small.en`, and `medium.en`.
   ![](media/whisper_model_selection.png)

6. Update the `server/config.json` file to set your desired Whisper model. For example, to use the `medium` model, set the `model` property to `medium`.

    ```json
    { "model": "medium" }
    ```

7. Start the Whisper Transcriber Service. The first time you run the service, it'll download the selected model. The download can take a few minutes, so depending on your internet speed, a timeout interval of 300 seconds is recommended.

    ```bash
    gunicorn --bind 0.0.0.0:5500 wsgi:app -t 300
    ```

8. Once the Whisper Transcriber Service starts, you should see output similar to the following.

    ```text
    [2023-06-04 18:53:46.194411] Whisper API Key: 17ce01e9-ac65-49c8-9cc9-18d8deb78197
    [2023-06-04 18:53:50.375244] Model: medium loaded.
    [2023-06-04 18:53:50.375565] Ready to transcribe audio files.
    ```

9.  Now, restart the Whisper Transcriber Service. The service will start much faster as the model is already downloaded without the timeout interval.

    ```bash
    gunicorn --bind 0.0.0.0:5500 wsgi:app
    ```

10. The `Whisper API Key` will be also be displayed. Save the `Whisper API Key` somewhere safe, you'll need the key to configure the Whisper client.
    ```text
    Whisper API Key: <key>
    ```

## Next steps

[Deploy the Whisper client](30-Whisper-Client-Setup)
