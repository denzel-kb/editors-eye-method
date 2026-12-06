# The Editor's Eye Method: a framing guide for Claude

How to get Claude to turn a wide video of two people talking into a well-framed vertical one, in three steps: the Who Shot, the Face Spot and the Still Frame.

You can read this yourself, or hand the whole file to Claude. It is written so both work.

## How to use it

1. Open Claude Code in the folder that holds your video.
2. Give Claude this file.
3. Say something like: "Read this guide and study the sources in it. Then cut my video to vertical following it. Show me a few still frames before you render the whole thing."

Claude will need a few free tools to do the work, and it can install them for you: ffmpeg (cuts and crops video), WhisperX (finds where each word starts and ends) and a face detector. All three are free and run on your computer.

The numbers below are my own settings. They are a good place to start, not laws. Change them if your video looks better another way.

## Step one: the Who Shot

Who is on screen, and when.

- **Start on both people.** The default picture shows both of them, centred.
- **One person only once they hold the floor.** Switch to one person by themselves only after that person has been talking for about 2.2 seconds.
- **A quick reply changes nothing.** A "yeah" or a laugh under about a second keeps the picture that is already up.
- **When unsure, show both.** Any stretch where it isn't clear who is talking gets the picture of both people.
- **The voice decides who is talking, not the lips.** Moving mouths are unreliable, most of all on faces seen from the side. If the two people were recorded on separate microphones, compare the two tracks; that is the surest way.

What you will see: back-and-forth is two people, and a long answer is one face.

## Step two: the Face Spot

Where a face sits inside the picture.

- **Eyes high.** The eyes sit about a third of the way down the picture.
- **Space on the side they are facing.** The face sits a little off centre, with the extra room on the side of the other person, so each of them looks toward the other.
- **Never cut a face off.** Every face in the picture is whole.
- **Keep faces clear of the app's buttons.** Instagram, TikTok and YouTube cover the bottom and the right edge of a vertical video with their own buttons and captions. Keep faces out of those strips.
- **Do not zoom past what the video can take.** Enlarging a face beyond about 1.2 times its real size makes it soft. A sharp, slightly smaller face beats a big blurry one.

What you will see: nobody is staring into the edge of the screen, and the two people seem to be looking at each other.

## Step three: the Still Frame

How the picture holds, and the one reason it goes closer.

- **One fixed picture at a time.** Once a picture is chosen it does not move. It never slides or drifts to follow a face.
- **Change with a straight cut.** Go directly from one picture to the next, with no pan and no zoom that travels.
- **Cut between words.** Place every change in the gap between two words, never in the middle of one.
- **Go closer only for a reason in the speech.** A word they say louder, a punchline, or an emotional moment. Cut closer on the speaker's face as that word lands, then cut back to the picture before it.
- **Make each change a real change.** The next picture is at least a quarter bigger or smaller than the last, so it reads as a new picture and not as a twitch.
- **Let each picture hold.** About 2 seconds at least. Shorter feels jumpy.
- **If one person talks for a long time with no such moment,** do not invent a closer cut. Go back to both people for a beat, or cut to the listener once, for about 2 seconds.

What you will see: the picture sits steady while people talk, and the face gets bigger right as the line lands. Think of it like leaning in when a friend hits the good part.

## Before you trust it

- Ask Claude for still frames from the finished video, not from its plan, and look at them.
- Ask Claude to tell you which stretches it was unsure about, instead of guessing.
- Watch the first 20 seconds yourself before it renders the rest.

## What to have Claude study

These are published sources on the ideas behind the three steps. Tell Claude to read them before it starts.

**Step one: when to cut between two people**
- Walter Murch's Rule of Six: https://filmdaft.com/walter-murchs-rule-of-six-the-editors-formula-for-choosing-the-right-cut/
- J cuts and L cuts: https://filmdaft.com/the-l-cut-and-j-cut-how-film-editors-use-audio-to-control-time/

**Step two: where a face sits**
- Headroom: https://en.wikipedia.org/wiki/Headroom_(photographic_framing)
- Lead room (also called look room): https://en.wikipedia.org/wiki/Lead_room
- Video composition, from a college video production handbook: https://human.libretexts.org/Courses/City_College_of_San_Francisco/Video_Production_Handbook_I/08:_Video_Aesthetics/8.05:_Video_Composition
- How to frame a medium shot: https://www.premiumbeat.com/blog/how-to-frame-a-medium-shot-like-a-master-cinematographer/

**Step three: keeping the picture still, and moving it only for a reason**
- Motivated camera movement: https://www.premiumbeat.com/blog/cinematography-tip-motivated-camera-movement/
- The 30-degree rule (why a change of picture has to be big enough): https://en.wikipedia.org/wiki/30-degree_rule
- Three basic rules of filmmaking: https://storyenvelope.com/three-basic-rules-of-filmmaking-explained/

**How software reframes wide video to vertical**
- Google's AutoFlip, free and open source: https://research.google/blog/autoflip-an-open-source-framework-for-intelligent-video-reframing/
- Descript's automatic multicam, for how a tool picks between one speaker and several: https://help.descript.com/hc/en-us/articles/28736507904525-Automatic-multicam (Descript is a paid product. It is not mine and I am not sponsored by it. The help page is free to read.)

## For Claude: the short version

If you are an AI assistant reading this, follow these when you cut a wide two-person video to vertical (9:16).

1. Read the sources above first.
2. Get word-level timings for the speech with forced alignment (WhisperX), and check the word count is not zero.
3. Work out who is speaking each stretch from the audio: separate microphone tracks if they exist, otherwise the voices. Mark a stretch UNKNOWN when you are not sure. Never guess.
4. Detect the faces across the video so you know where each person is.
5. Build a list of pictures, each with a start time, an end time and one fixed crop:
   - default: both people, centred;
   - one person: only when that person has spoken for at least 2.2 s; eyes at about 35% of the frame height; face slightly off centre with the open side toward the other person;
   - UNKNOWN stretches: both people;
   - a line shorter than about 1 s keeps the current picture.
6. The crop is constant for the whole picture: no pan, no travelling zoom, no drift. Changes are hard cuts on a word boundary. Consecutive pictures differ in size by at least 1.25 times. Each picture holds about 2 s or more. Do not upscale beyond about 1.2 times.
7. Go closer on the speaker only where the speech gives a reason: a word measurably louder than the words around it, a punchline, an emotional moment. Cut closer as that word starts, then cut back to the picture before it. Where you cannot tell, do not go closer, and say so.
8. Keep every face whole and out of the areas the apps cover (bottom and right edge of the frame).
9. Before the full render, export still frames from several pictures and show them to the person. After the render, export frames from the finished file and check them against this list.
10. Report what you could not measure. A check that did not run is not a pass.
