# Install the OpenAI Whisper Transcriber Client

The following document describes three ways to interact with the OpenAI Whisper Transcriber Service.

1. The Whisper Transcriber Client app is the most capable.
2. The Whisper Transcriber Web Client is the most convenient.
3. And using Postman to call the Whisper Transcriber Service REST API is useful for testing.

The following section describes how to install the Whisper Transcriber Client app on the same computer as the Whisper Transcriber Service.

![](media/architecture.png)

## The Whisper GUI app

The Whisper GUI app provides a richer experience and allows you to transcribe pre-recorded audio files and audio recorded from your microphone.

If you are running the Whisper Transcriber Service on WSL and you want to run the Whisper GUI app on a different computer, then you need to run the [proxy app](#proxy-app-for-windows-wsl) on the same computer as the Whisper service. The proxy is required as the Whisper Transcriber Service REST API is not accessible from outside the Windows WSL environment. The proxy app will forward the REST API calls to the Whisper Transcriber Service.

![](media/openai_whisper_gui.png)

### Install the GUI client perquisites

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
| Install the latest version of [Python](https://www.python.org/downloads/). At the time of writing, version 3.11.3. | macOS ships with Python 3.9.6.                                                              | Ubuntu ships with Python, but you will need to install pip3: `sudo apt install python3-pip`       |
| Install the required Python libraries: `pip3 install -r requirements.txt`                        | Install the required Python libraries: `pip3 install -r requirements.txt`  | Install the required Python libraries: `pip3 install -r requirements.txt`  |
| | Install Tkinker: `brew install python-tk` | Install Tkinker: `sudo apt-get install python3-tk` |
| | Install PyAudio: `brew install portaudio` |  |

### Start the Whisper app

To start the Whisper GUI app, run the following command from the `client` folder.

```bash
python3 whisper_gui.py
```

### Using the Whisper GUI app

1. The Whisper server endpoint defaults to `localhost`. If you are connecting to the remote Whisper server then enter the IP address or hostname of the remote server.
2. If you wish to transcribe a pre-recorded audio file, select `Audio folder` to choose the folder containing your audio files, then from the dropdown list, select the audio file to be transcribed, then select `Transcribe`. The audio file will be sent to the Whisper Transcriber Service and the transcription will be displayed in the `Transcription` text box.
3. If you wish to transcribe audio from your microphone, select `Microphone`, then record your audio. When done, select `Stop recording` and the audio will be sent to the Whisper Transcriber Service and the transcription will be displayed in the `Transcription` text box.


## The Web app

On the same computer as the Whisper Transcriber Service, you can run the Whisper Transcriber Web app.

![](media/openai_whisper_web.png)

### Install the Web App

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



## Testing with Postman

The easiest way to test the Whisper Transcriber Service is with [Postman](https://www.postman.com/).

1. Create a new HTTP request
2. Select `POST`
3. Enter the endpoint of your flask server. Eg, `http://<HOST ADDRESS>:5500/transcribe`
4. Select `Body`, then select `binary`
5. Select the audio file you wish to transcribe
6. Select `Send`

![The image is a screenshot of Postman for sending an audio file](media/postman.png)

The audio file will be transcribed and when complete, will return a JSON document with the transcription. Here's an example of a transcription that was a mix of English questions with Tagalog replies.

```json
{
    "transcription": " Hi, so how was the gym today? Mabuti. Madaming tao. So what did you do? Ginamit ko yung treadmill. Did you do any stretching? Hindi. Not today? Hindi ngayong araw."
}
```

## Proxy App for Windows WSL

If you are running the Whisper Server in WSL and want to run the Whisper GUI app from a different computer then you need to run the `proxy.py` app on the same machine as the Whisper Transcriber Service. This is because the Whisper Transcriber Service REST API is not accessible from outside the Windows WSL environment. The `proxy` app runs on Windows and will forward the REST API calls to the Whisper Transcriber Service running in WSL

### Install the Proxy App

1. On the Windows machine that is running the Whisper Transcriber Service, install the latest version of [Python](https://www.python.org/downloads/) on Windows. At the time of writing, version 3.11.3.
1. Install the [git client](https://git-scm.com/downloads) if it's not already installed.
1. From a command prompt, clone the Whisper Transcriber Service Sample repository.

   ```bash
   git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
   ```

1. Navigate to the `proxy` folder.

   ```bash
   cd OpenAI-Whisper-Transcriber-Sample/proxy
   ```
1. Install the required libraries.
   
   ```bash
   pip3 install -r requirements.txt
   ```
1. Start the proxy app.

   ```bash
   python3 proxy.py
   ```

   The app will start, showing the IP addresses that app is using.

   ![](media/proxy_service.png)

## Finished

Congratulations! You have successfully installed and tested the Whisper Transcriber Service Sample 🎉

## Next deploy the Whisper client for your system

- [Windows client](31-Whisper-Windows-Client)
- [macOS client](32-Whisper-macOS-Client)
- [Linux client](33-Whisper-Linux-Client)