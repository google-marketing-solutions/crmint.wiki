## Step by step deployment

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal:

```sh
# Double check if a Cloud Project is selected.
[ "$GOOGLE_CLOUD_PROJECT" == "" ] && echo -n 'Input a Cloud Project ID: ' && read project_id && gcloud config set project "$project_id"

# Install the command-line.
bash <(curl -Ls https://raw.githubusercontent.com/google/crmint/master/scripts/install.sh) dev

# Create a stage definition for your environment.
crmint stages create

# Re-run the setup in case new elements are needed.
crmint cloud setup

# Deploy the updated App Engine services.
crmint cloud deploy
```

**Congratulations, you have deployed CRMint from the dev branch!**