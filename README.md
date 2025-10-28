# Google Tag Manager Server Side Container manual deploy to Heroku

I initially created this repository to simplify the process of deploying GTM server-side containers on Heroku, which was free at the time. However, since Heroku’s pricing model has changed, this repository is no longer actively maintained.

## Deploy to Heroku

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy?template=https://github.com/ivanmonteiro/google-tag-manager-server-side-container)


## Instructions

First [create a Tag Manager server side container](https://developers.google.com/tag-manager/serverside#create_a_new_tag_manager_server-side_container) and selecet "Manual deploy" option to get your container key.

![Screenshot](google-tag-manager-server-side-config.jpg)

### Deploy the preview server

Create one preview container using the "Deploy to Heroku" button above. Fill your `CONTAINER_CONFIG` key, set `RUN_AS_PREVIEW_SERVER` to false and leave `PREVIEW_SERVER_URL` empty.

![Screenshot](google-tag-manager-server-side-container-preview-server-manual-deploy-heroku-1.jpg)

After the deploy is complete copy the url of the preview server you just created.

To verify if the deploy was successful go to https://your-preview-server.herokuapp.com/healthz. The status should be "ok".

![Screenshot](google-tag-manager-server-side-container-preview-healthz.jpg)

### Deploy the server side container

Now create a new container using the "Deploy to Heroku" button above. Fill your `CONTAINER_CONFIG` key. Set `RUN_AS_PREVIEW_SERVER` to false and fill the `PREVIEW_SERVER_URL` with the url you just copied.

![Screenshot](google-tag-manager-server-side-container-manual-deploy-heroku-2.jpg)

Verify it going to the url https://your-server.herokuapp.com/healthz. The status should be "ok".


## Further Reading

https://developers.google.com/tag-manager/serverside/manual-setup-guide

https://developers.google.com/tag-manager/serverside#create_a_new_tag_manager_server-side_container
