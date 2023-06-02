# Whisper transcriber server installation

The ideal and most performant configuration for running the OpenAI Whisper sample is with Windows with WSL 2 and an NVidia GPU or a Linux desktop system with an NVidia GPU.

You can also run the Whisper transcriber server on Windows, macOS, or Linux (tested on Ubuntu) systems [without an NVidia GPU](OpenAI-Whisper-Transcriber-Sample/wiki/23-Whisper-Server-no-GPU). The performance will be slower but more than acceptable when using smaller Whisper models.

![](media/architecture.png)


## Next deploy the Whisper server for your system

- [Windows WSL with NVidia GPU](21-Whisper-Server-WSL)
- [Ubuntu with NVidia GPU](22-Whisper-Server-Ubuntu)
- [Systems with no NVidia GPU](23-Whisper-Server-no-GPU)