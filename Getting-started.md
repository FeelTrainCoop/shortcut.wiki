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

Next, we need to give Shortcut programmatic write access to this bucket. We'll do this the way Amazon suggests, which is to create an IAM user just for Shortcut.

* Go to [your IAM dashboard](https://console.aws.amazon.com/iam/).
* Click "Users" in the left-hand menu
* Click "Add User" at the top
* Pick a user name
* Select "Programmatic access" under "Access type" and hit "Next"
* Select "Create Group"
* Scroll down (or use the search filter) and find "AmazonS3FullAccess" and tick the box
![A screenshot of this portion of the S3 user interface.](https://raw.githubusercontent.com/FeelTrainCoop/shortcut/master/doc-assets/getting-started/group-permissions.png?token=AAQQ1gPN6WVtw6ALeddPOiKTCxjoMoH-ks5Z3SaDwA%3D%3D)