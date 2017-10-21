Shortcut is comprised of a client and a server. These are managed as separate npm projects in the `client/` and `server/` directories. (_Note: This is largely a relic of when these were completely separate git repos, and it means we have different `package.json` files for each repo and also some duplication between configuration files. A short-term goal for the project is to consolidate all this stuff and reduce duplication._)

# Technologies used

The client is a React app using [Material UI v1.x](https://material-ui-next.com/) for its UI elements. The server is written in Node.js 8 and we use a number of ESNext language features. The application server is Express.js, using Passport to handle all Oauth stuff. We use npm-canvas to do serverside canvas rendering of the animations. At the moment we require the use of an Amazon S3 bucket to host custom files created by users (we don't want people potentially arbitrarily filling the hard drive of the our server!).

On both the client and server, Paper.js is used to generate the canvas animations.

We use `npm run` scripts to manage development workflow, and we use webpack to build and optimize the client.

We use ffmpeg to preprocess the episode audio for streaming, and we use Gentle to do the forced alignment of transcript text (i.e., matching each word of the transcript to a time code).

# High level information flow

The way Shortcut works, briefly, is:

* The client loads an episode's audio in the [HTTP Live Streaming](https://developer.apple.com/streaming/) format, which allows chunks of an episode to be loaded on demand. This is really helpful for mobile performance.
* At the same time, the client loads an episode's aligned transcript data.
* Using this data, we render a transcript in text for a user to select. Based on their selection, we generate on the client side a live canvas animation with the audio synchronized to the animation.
* When the user likes their preview animation, they hit "submit" and a request is made to the server with all the animation paramaters chosen by the user
* The server then re-renders the animation in [Node Canvas](http://npmjs.com/package/canvas), generating every frame locally and then using ffmpeg to stitch them back together into an mp4 and also to overlay the appropriate trimmed portion of the source audio
* The mp4 is then uploaded to s3 and served back down to the client, which renders it locally for the user to download
* At this point the user can also ask the server to post the mp4 directly to Twitter or Facebook (if the user has previously authorized write access for the Shortcut app via Oauth flow)