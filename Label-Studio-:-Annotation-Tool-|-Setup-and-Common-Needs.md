# Label Studio : Annotation Tool | Setup and Common Needs

**Author:** Enfa George

## Table of Contents

- [What is Label Studio?](what-is-label-studio?)
- [Academic License](#academic-license)
- [Hosting Label Studio Locally](#hosting-label-studio-locally)
- [Working with Label Studio](#working-with-label-studio)


<br>


## What is Label Studio?

[Label Studio](https://labelstud.io/) is a versatile, open-source data labeling platform that offers customizable features for data annotation projects. You can label images, audio, text, time-series data, video, and multi-domain data within Label Studio. You can run Label Studio locally or on a server. Label Studio has two versions: Community Edition and Enterprise. 

<br>


## Academic License

To enhance your experience with Label Studio, consider the Label Studio Enterprise version. Opting for the Enterprise version offers several benefits, my top three are : 

1. **Hosting Convenience:** Supports up to 200,000 records without the need for self-hosting.
2. **Ease of Setup:** Basic setup changes, such as adjusting the number of annotations required for item completion, are simplified through a user-friendly dropdown box, unlike the SDK adjustments required in the community version.
3. **Advanced Analytics:** Access detailed statistics directly from the dashboard, including annotation agreement (both simple and weighted), average annotation time, and label distribution.

The Enterprise edition is available for _free_ under the Label Studio Academic Program. Application is straightforward, and approvals can be rapid, based on my experience, within just 3 hours.

🔗 [Apply for the Label Studio Academic Program](https://labelstud.io/academic/)<br>
🔗 [Compare Community and Enterprise Features](https://labelstud.io/guide/label_studio_compare)


<br>


## Host Locally

Follow these steps to set up Label Studio on your local machine. Instructions were written for the community version, but haven't been verified for the enterprise edition. 

1. **Install Label Studio via pip:**

    ```bash
    pip install label-studio
    ```

2. **Install ngrok:**

    Using ngrok to expose your local Label Studio server to the internet enhances collaborative capabilities among annotators. Refer to the ngrok [installation instructions](https://ngrok.com/docs/getting-started/?os=linux).

    ```bash
    wget <NGROK_INSTALL_LINK>
    sudo tar xvzf ./ngrok-latest.tgz -C <TARGET_INSTALLATION_DIRECTORY>
    # Example: tar xvzf ngrok-v3-stable-linux-amd64.tgz -C /work/<username>/<projectname>/venv/bin
    ngrok config add-authtoken <your_authentication_token>
    ```

3. **Enable Local File Storage:**

    By default, local file storage is disabled in Label Studio. You probably want to backEnable it using:

    ```bash
    export LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED=true
    ```

    Verify the setting with:

    ```bash
    echo $LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED
    ```

4. **Start Label Studio:**

    Specify a port number when starting Label Studio.

    ```bash
    label-studio start --port <port_number>
    ```

5. **Initiate ngrok Tunneling Service:**

    Start the ngrok tunneling service to make your local server accessible online.

    ```bash
    ngrok http --domain=<domain_name> <port_number>
    # Example: ngrok http --domain=informed-troll-distinctly.ngrok-free.app 8085
    ```

6. **Configure Target Path for File Storage:**

    Navigate to `Settings > Cloud Storage > Add Target Storage > Local Files` and provide the absolute path for storing files.

    Example path: `/work/<username>/<projectname>/annotation_interface/target`

  

7. **Adjust Default Annotation Requirements:**

    To change the default setting of the required number of annotations for a document to be considered complete:

    ```bash
    wget --method=PUT \
      --header="Content-Type: application/json" \
      --header="Authorization: Token <YOUR_TOKEN_NUMBER>" \
      --body-data='{"maximum_annotations": <TARGET_NUMBER_OF_ANNOTATIONS>}' \
      --output-document - \
      http://<project_link>/api/projects/<PROJECT_ID>
    ```


<br>


## Working with Label Studio 

1. Consider joining the Label Studio Slack Community and/or the label-studio channel on the EB Research Slack.
2. To integrate the label studio interface with your python project, consider using their [SDK.](https://labelstud.io/sdk/index.html).
3. To make quick changes to your label studio project, check out their [API Reference.](https://labelstud.io/guide/api)