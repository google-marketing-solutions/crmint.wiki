## Step by step deployment

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://lh5.googleusercontent.com/h8M5cpTVH8fJMnvOB8Dh6heBOkS3nBmHeKAXRcpn3uGud5_k_NqyZfc4lxuI-6tnGEiouiZCZxSVeg=w1407-h780-rw)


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