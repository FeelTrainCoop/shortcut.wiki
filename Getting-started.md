I have a podcast, what do I do

GET IT RUNNING LOCALLY ON MAC OS X

Install homebrew
Install git, install nodejs 6+, install node-gyp
INSTALL FFMPEG via brew

brew install pkg-config cairo libpng jpeg giflib
git clone git@github.com:FeelTrainCoop/shortcut.git
cd shortcut/client/
npm install
cd ../server
npm install

cp .env-template .env

npm start

open a new terminal

cd shortcut/client

npm run serve

open localhost:8000 in a web browser, going to take up to 10-15 seconds to load the first time because of webpack compiling, but will hotload after that!

will have an empty “recent episodes” list. now it’s time to add an episode!

first, you can try this sample “podcast episode” … it’s really just a few sentences long but is an instructive test

*download instructions, run on a server, have CORS enabled*

SET THE DATABUCKET ON CLIENT AND SERVER

…we should probably unify these!

## Set up your AWS S3 bucket

The Shortcut server creates the videos and then uploads them to S3 for semi-permanent storage and access. Because users then download those videos, we need to create a public-readable S3 bucket.

* Log in to AWS
* Go to [your S3 dashboard](https://s3.console.aws.amazon.com/s3/).
* Click "Create Bucket"
* Name it something like `shortcut-my-project`
* Select a region, ideally one geographically close to most of your listeners
* Click "Next" twice to get to "Set Permissions" and under "Manage public permissions" select "Grant public read access to this bucket" (videos are created and uploaded to S3, so users need to be able to download those videos)
* Hit "Next" and then "Create Bucket"

In your `server/.env` file, put your region code and S3 bucket name in the following variables:

```bash
AWS_REGION=your-region-code
AWS_S3_BUCKET_NAME=your-bucket-name
```

If you're having trouble finding your region code, just look at the browser URL when you're viewing your S3 bucket in the console. It'll look something like `https://s3.console.aws.amazon.com/s3/buckets/your-bucket-name/?region=your-region-code&tab=overview`, so you can just grab the region code from there.

Next, we need to give Shortcut programmatic write access to this bucket. We'll do this the way Amazon suggests, which is to create an IAM user just for Shortcut.

* Go to [your IAM dashboard](https://console.aws.amazon.com/iam/).
* Click "Users" in the left-hand menu
* Click "Add User" at the top
* Enter a user name
* Select "Programmatic access" under "Access type" and hit "Next"
* Select "Create Group"
* Enter a group name ("s3-full-access" is fine)
* Scroll down (or use the search filter) and find "AmazonS3FullAccess" and tick the box
![A screenshot of this portion of the S3 user interface.](https://raw.githubusercontent.com/FeelTrainCoop/shortcut/master/doc-assets/getting-started/group-permissions.png?token=AAQQ1gPN6WVtw6ALeddPOiKTCxjoMoH-ks5Z3SaDwA%3D%3D)
* Click "Create Group"
* Ensure that your new group is selected in the group selection dialog, then click "Next: Review"
* Click "Create User"

Now you should see an access key and a secret key (the secret key needs to be revealed by clicking "Show"). Copy both of those values and put them in your `server/.env` file as 

```bash
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-access-key
```

Start your server!

```bash
cd server/
npm start
```

## Pre-process your sample episode

Episodes need to have their waveform data pre-processed and uploaded to S3. The sample episode is ID number 580, so go to the following URL in a browser:

http://localhost:3000/api/ABC123/update/580

`ABC123` is the default `API_HASH` variable set in `server/.env`. `580` corresponds to the episode number. So our API for updating episodes is `${YOUR_SERVER}/api/${API_HASH}/update/${EPISODE_ID}`.

Wait a while, potentially for a few minutes, for processing to occur. You'll eventually get a success message like: `{"status":"success","showNumber":"580"}`.

Now your test podcast is ready to be shared via Shortcut!

## Test it out!

Make sure you're running both the Shortcut server (`npm start` in the server directory) and the local dev server for Shortcut client (`npm run serve` in the client directory).

The server runs on `localhost:3000` and the dev client runs on `localhost:8000` -- go to http://localhost:8000 now and you should see a landing page that looks like this:

(TODO: picture of landing page once the test episode data is created)

Click on the episode, select some text to share, click "Next", and you should have a playable, downloadable, shareable MP4 clip!