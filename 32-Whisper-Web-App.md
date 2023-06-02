# The Whisper Web App

On the same computer as the Whisper Transcriber Service, you can run the Whisper Transcriber Web app. The web app is a simple web page that allows you to select an audio file and transcribe it using the Whisper Transcriber Service.

![](media/openai_whisper_web.png)

## Install the Web App

You can install the Whisper Transcriber Web app on Windows, macOS, and Linux. Note, **important**, on Windows, install the web app on Windows, not in WSL.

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
| Install the latest version of [Python](https://www.python.org/downloads/). At the time of writing, version 3.11.3. | macOS ships with Python 3.9.6.                                                              | Ubuntu ships with Python, but you will need to install pip3 `sudo apt install python3-pip`       |
| Install the required Python libraries: `pip3 install requests`                        | Install the required Python libraries: `pip3 install requests` | Install the required Python libraries: `sudo pip3 install requests` |

### Start the Web App

1. Run the following command to start the Whisper Transcriber Web app.

   ```bash
    python3 whisper_web.py
    ```

1. Open a web browser and navigate to `http://localhost:5500/` or from a different computer, navigate to `http://<HOST ADDRESS>:5500/`.

   ![](media/openai_whisper_web.png)

## Finished

Congratulations! You have successfully installed and tested the Whisper Transcriber Service Sample 🎉