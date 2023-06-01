# Install the OpenAI Whisper Transcriber Client

The following document describes three ways to interact with the OpenAI Whisper Transcriber Service.

1. The Whisper Transcriber Client app
2. The Whisper Transcriber Web Client
3. And using Postman to call the Whisper Transcriber Service REST API.

The following section describes how to install the Whisper Transcriber Client app on the same computer as the Whisper Transcriber Service.

If you are running the Whisper Transcriber Service on Windows WSL and you want to access the Whisper Transcriber Service from a different computer, then you also need to run the [proxy app](#proxy-app-for-windows-wsl) as the Whisper Transcriber Service REST API is not accessible from outside the Windows WSL environment.

![](media/architecture.png)

## The Web app

On the same computer as the Whisper Transcriber Service, you can run the Whisper Transcriber Web app.

![](media/openai_whisper_web.png)

### Install the Web App

You can install the Whisper Transcriber Web app on Windows, macOS, and Linux. Note, **important**, on Windows, install the web app on Windows, not in WSL.

| Windows                                                                                                            | macOS                                                                                       | Linux                                                                                            |
|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Install the latest version of [Python](https://www.python.org/downloads/). At the time of writing, version 3.11.3. | macOS ships with Python 3.9.6.                                                              | Ubuntu ships with Python, but you will need to install pip3 `sudo apt install python3-pip`       |
| Install the requires Python libraries: `pip3 install requests`                        | Install the requires Python libraries: `pip3 install requests` | Install the requires Python libraries: `sudo pip3 install requests` |

### Start the Web App

1. From a command prompt, clone the Whisper Transcriber Service Sample repository.

   ```bash
   git clone https://github.com/gloveboxes/OpenAI-Whisper-Transcriber-Sample.git
   ```

1. Navigate to the `client` folder.

   ```bash
   cd OpenAI-Whisper-Transcriber-Sample/client
   ```

1. Run the following command to start the Whisper Transcriber Web app.

   ```bash
    python3 whisper_web.py
    ```

1. Open a web browser and navigate to `http://localhost:5500/` or from a different computer, navigate to `http://<HOST ADDRESS>:5500/`.

   ![](media/openai_whisper_web.png)


## The Whisper GUI app

1. See the `Setup` section of the [OpenAI Whisper Project Description](https://pypi.org/project/openai-whisper/) page.
1. At the time of writing, May 2023, I used Python 3.11.3 and PyTorch 11.7 and the project worked as expected.

## Installing the GUI client perquisites

![](media/openai_whisper_gui.png)

To run the OpenAI Whisper Client app, you need to install the required Python Libraries and Tkinker.

| Windows                                                                                                            | macOS                                                                                       | Linux                                                                                            |
|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Install the latest version of [Python](https://www.python.org/downloads/). At the time of writing, version 3.11.3. | macOS ships with Python 3.9.6.                                                              | Ubuntu ships with Python, but you will need to install pip3 `sudo apt install python3-pip`       |
| Install the requires Python libraries: Change to the `client` folder, then run `pip3 install -r requirement.txt`                        | Install the requires Python libraries: Change to the `client` folder, then run `pip3 install -r requirement.txt`  | Install the requires Python libraries: Change to the `client` folder, then run `pip3 install -r requirement.txt`  |
| | Install Tkinker: `brew install python-tk` | Install Tkinker: `sudo apt-get install python3-tk` |
| | Install PyAudio: `brew install portaudio` |  |

<!-- ### Install Python on Windows

1. Download the latest version of [Python](https://www.python.org/downloads/). At the time of writing, version 3.11.3.


### Installing Tkinker on Linux

```bash
apt-get install python-tk
```

### Installing Tkinker on macOS

https://people.csail.mit.edu/hubert/pyaudio/

```bash
brew install python-tk
brew install portaudio
``` -->


## Testing with Postman

You can use Postman to interact with the Whisper Transcriber Service.

The easiest way is with [Postman](https://www.postman.com/).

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

