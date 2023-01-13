## Step by step deployment

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal (replacing the `YOUR_USERNAME` and `YOUR_BRANCH` variables with meaningful values):

```sh
# Install the command-line.
YOUR_USERNAME="..."
YOUR_BRANCH="..."
source <(curl -Ls https://raw.githubusercontent.com/$YOUR_USERNAME/crmint/$YOUR_BRANCH/scripts/install.sh) $YOUR_BRANCH

# Create a stage definition for your environment.
crmint stages create

# Checks a few things
crmint cloud checklist

# Re-run the setup in case new elements are needed.
crmint cloud setup

# Ensures the database schema is up-to-date.
crmint cloud migrate

# Retrieve the frontend URL when it's ready.
crmint cloud url
```

**Congratulations, you have deployed CRMint from a custom branch!**