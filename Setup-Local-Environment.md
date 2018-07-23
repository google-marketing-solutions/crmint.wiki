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


## macOS setup

**Install dependencies**

```sh
$ brew install coreutils python
````

## Setup the virtualenv

**Install virtualenvwrapper lib**

It will ensure all dependencies are concealed into a virtualenv, to avoid conflicts with other projects that you might have.

```sh
$ pip install virtualenvwrapper
$ echo "" >> ~/.bashrc && cat <<EOF >> ~/.bashrc
# Python virtualenv wrapper
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
export VIRTUALENVWRAPPER_PYTHON=$(which python)
export VIRTUALENVWRAPPER_VIRTUALENV=`brew --prefix`/bin/virtualenv
source `brew --prefix`/bin/virtualenvwrapper.sh
EOF
```

**Create the virtualenv**

```sh
$ mkvirtualenv crmint
````

## Configure the project

**Clone the repository**

```sh
$ git clone https://github.com/google/crmint.git
$ cd crmint
```

**Run the setup commands**

```sh
$ workon crmint
(crmint)$ bin/app setup
(crmint)$ bin/app dev setup
(crmint)$ bin/app dev do requirements
(crmint)$ pip install -r backends/tests/requirements.txt
```