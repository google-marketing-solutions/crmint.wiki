## Step by step update

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal (replacing the `YOUR_USERNAME` and `YOUR_BRANCH` variables with meaningful values):

```sh
# Double check if a Cloud Project is selected.
[ "$GOOGLE_CLOUD_PROJECT" == "" ] && echo -n 'Input a Cloud Project ID: ' && read project_id && gcloud config set project "$project_id"

# Install/Update the command-line
YOUR_USERNAME="..."
YOUR_BRANCH="..."
bash <(curl -Ls https://raw.githubusercontent.com/$YOUR_USERNAME/crmint/$YOUR_BRANCH/scripts/install.sh) $YOUR_BRANCH

# Create a stage definition for your environment (if not already available).
crmint stages create

# Re-run the setup in case new elements are needed.
crmint cloud setup

# Ensures the database schema is up-to-date.
crmint cloud migrate

# Retrieve the frontend URL when it's ready.
crmint cloud url
```

**Congratulations, you have updated CRMint!**