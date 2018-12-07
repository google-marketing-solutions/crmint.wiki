## Step by step update

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal:

```sh
cd crmint
git fetch origin
git checkout dev
git pull --rebase

# Install the command-line
virtualenv --python=python2 venv
. venv/bin/activate
pip install -e cli/

# Migrate the old-stage definition to the new-stage definition
crmint stages migrate

# Re-run the setup in case new elements are needed.
crmint cloud setup

# Deploy the updated App Engine services.
crmint cloud deploy
```

**Congratulations, you have updated CRMint!**