## Install the Google Cloud SDK

1. [Download the Cloud SDK for your platform](https://cloud.google.com/sdk/docs/)
1. Move it to your home directory
1. Run the install script: `$ ~/google-cloud-sdk/install.sh`
1. Add the sdk path to your .bashrc config file
    ```sh
    $ echo "" >> ~/.bashrc && cat <<EOF >> ~/.bashrc
    # gcloud command line
    export GOOGLE_CLOUD_SDK=$HOME/google-cloud-sdk
    EOF
    ```
1. Reload the new definitions: `$ source ~/.bashrc`
1. Initialize the SDK: `$ gcloud init`


## Configure your local environment

**Clone the repository**

```sh
$ git clone https://github.com/google/crmint.git
$ cd crmint
```

**Run CRMint locally**
```sh
$ export GOOGLE_CLOUD_PROJECT='your-google-cloud-project-id'
$ docker-compose build
$ docker-compose up
````

Congrats, you are now able to access your local CRMint interface!