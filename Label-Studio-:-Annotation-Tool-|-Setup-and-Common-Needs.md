Author: Enfa George

Document is work in progress

[LabelStudio](https://labelstud.io/) is an open-source, customizable data labeling Platform. This wiki contains instructions on setup and common needs.


1. Install using pip

    ```bash
    pip install label-studio
    ```

2. Install ngrok

   Exposing your local Label Studio server to the internet via ngrok can facilitate collaboration among annotators. Find installation       instructions [here](https://ngrok.com/docs/getting-started/?os=linux)

    ```bash
    wget <NGROK INSTALL LINK>

    sudo tar xvzf ./ngrok-latest.tgz -C <TARGET INSTALLTION DIRECTORY>

    # I used tar xvzf ngrok-v3-stable-linux-amd64.tgz -C /work/<user name>/<project name>/venv/bin

    ngrok config add-authtoken <add you authentication token from ngrok here>
    
    ```


3. Label Studio allows files to be backed up locally, but local storage is disabled by default in Label Studio. It needs to be reset.

    ```bash
    export LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED=true
    ```

   You can verify it using the command below.

    ```bash
    echo $LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED
    ```

4. Start Label Studio

    ```bash
    label-studio start --port <port number> 
    ```
5. Start the ngrok [tunneling](https://www.cloudflare.com/en-gb/learning/network-layer/what-is-tunneling/) service

   ```bash
   ngrok http --domain=<domain> <port number>
   # Example usage:  ngrok http --domain=informed-troll-distinctly.ngrok-free.app 8085
   ```

6. Set the target path for storing files

   Go to Settings> Cloud Storage > Add Target Storage > Local files. Ensure to give the absolute path.
   Example path: ``/work/<username>/<projectname>/annotation_interface/target``

   ![add target path](../docs/img/target_path.png)

7. By default, the number of annotations needed for a document to be marked as completed in one. This is unlikely to be our need. To change this default setting : 

```
wget --method=PUT \
  --header="Content-Type: application/json" \
  --header="Authorization: Token <YOUR TOKEN NUMBER>" \
  --body-data='{"maximum_annotations": <TARGET NUMBER OF ANNOTATIONS}' \
  --output-document - \
  http://<project link>/api/projects/<PROJECT ID>
```


