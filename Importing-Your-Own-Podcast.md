Getting your own podcast content into Shortcut involves two major steps: obtaining a transcript, aligning the transcript. Along the way we'll be organizing our files.

# Get your files ready

Create a directory on your hard drive where you're going to store the episode data for Shortcut. We'll call this the "Shortcut data directory". This will eventually be served on a local http server, so if you already have a directory that serves on `localhost`, drop it in there. Otherwise just create a directory wherever it makes sense for you.

Pick an episode of your podcast that you want to test Shortcut with and decide on a unique ID for the episode. Many podcasts just use their episode number as the unique ID, since no two episodes share the same episode number. The ID can be any alphanumeric string, so if it's your third episode, "3" or "s01e03" or "ep3" can all work.

Create a subdirectory in your Shortcut data directory with the same name as the ID of the episode.  Grab the mp3 of the episode (convert it to mp3 if it's in another format) and put it in that new directory. Make sure the mp3 file has the same name as the ID, too.

Let's say your episode is "s01e03". At this point you should have a folder structure like this:

```plaintext
/path/to/data/
/path/to/data/s01e03/s01e03.mp3
```

# Obtaining a transcript

You'll want a clean text transcript of your podcast audio. If you already have one, you can skip down to "aligning the transcript".

You can use any transcription service you like, including doing it yourself, but for fast and cheap transcription we recommend [Temi](https://www.temi.com), which provides fast, accurate machine-generated transcription at $0.10/minute, so only $6 for a one-hour podcast episode.

You can request a free transcription as part of their trial, so let's do that now. Go to https://www.temi.com and click "Select Audio/Video File" on their landing page. It'll ask you a few questions (hopefully you have pretty decent audio quality in your podcast recording). Click "proceed" to move on, and select your test podcast episode. Give them a valid email address and click "Send". In about 5-10 minutes you'll get an email with a link to a tool that lets you preview your episode transcript.

Once you get that email and click the link to go to their Transcript Editor tool, you'll see what looks like a word processor. You can press play to hear a preview of the transcript, and you can directly edit the transcript as well. You might find [their tutorial video](https://www.youtube.com/watch?v=iAJ3UA-N6q4&feature=youtu.be) helpful here, too. Once you're happy with the transcript (or once you get impatient and decide "good enough"), you can select "Save" and then "Download". You'll be prompted with some options -- next to "Speaker names" and "Timestamps" select "Remove". This will give you just the text of the speech without any extra data. Then select "TXT" as the filetype and click "Download". You'll get a plain text file with the transcription of your speech, which you can go ahead and save.

# Aligning the transcript

# Organizing your files