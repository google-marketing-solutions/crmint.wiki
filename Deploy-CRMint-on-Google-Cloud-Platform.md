## Step by step deployment

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal:

```sh
git clone https://github.com/google/crmint.git
cd crmint

# Configures the GCP project with the resources needed.
bin/app cloud setup

# Deploy the App Engine services.
bin/app cloud deploy
```

**Congratulations, you have deployed CRMint!**