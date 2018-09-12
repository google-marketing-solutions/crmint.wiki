> Nightly builds are still under test by our technical team. Please reach out to us in case of an issue.

## Step by step update

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal:

```sh
cd crmint
git fetch origin
git checkout nightly

# Re-run the setup in case new elements are needed.
bin/app cloud setup

# Deploy the updated App Engine services.
bin/app cloud deploy
```

**Congratulations, you have updated CRMint!**