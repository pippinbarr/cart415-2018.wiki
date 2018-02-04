# Lights, Camera Prototype Group-Based Playtesting and Discussion

## Playtesting instructions

- Form groups of 3 according to the desks you are sitting at so you can each play each others' prototypes (if we end up with one group of 2 or 4 that's fine)
- For each game spend __10 minutes__ playing and discussing
  - Play it as a group (the developer can demo the game or the other group members can play it)
  - Discuss the game according to the approach outlined below
  - By the end you should be confident that any member of the group can speak intelligently about the prototype, its intent, and what it tells us about lights and camera in games (and beyond)

### Prototype discussion steps

1. The _artist/developer_ describes their goals with the work, including how it may have changed over the process. Aim to be _clear_ about what the prototype is intended to convey.
2. The _others_ offer positive feedback about their experience/understanding of the prototype. Aim to be specific in your discussion here, avoid generalities.
3. The _artist/developer_ asks the others questions about their experience/perception. The more specific the questions the better.
4. The _others_ ask the artist/developer questions about the work. Aim for neutrality here, but this is a good place to push developer to think more deeply about their work's potential.

## Lights, Camera Prototype Class Discussion

- We will discuss the prototypes as a class by volunteering our thoughts about specific work that impressed us or made us think differently about the subject matter
- Every student should be ready to speak about both their own prototype in reflection on the discussion and about their group-mates' prototypes

# Sound in Videogames

## "The standard", SFX and Music

- Diegetic and extra-diegetic __sound effects__
  - The explosions and engines in Tanks! are diegetic
  - The launch sound is extra-diegetic (?)
  - Why do we need extra-diegetic SFX? Do we?
- Diegetic and extra-diegetic __music__
  - The music in Tanks! is presumably extra-diegetic? What would it mean if it were not? How could you indicate this through design?
- Diegetic __ambient sound__
  - [v r 1]() as an example of incredible simple ambient sound

## Dialog

- Many games have dialog as audio (What are the risks/rewards of this? What does dialog imply/achieve?)
- [Bioshock]() and others as an example of dialog audio as narrative context
- [The Witness]() as an example of dialog audio for philosophical context 
- [The Stanley Parable]() as an example of _interactive narration_ as opposed to dialog (see also: _Bastion_)

## Perception

- Hearing is a skill and can be turned into a gameplay mechanic
- [Blind Drive]() is an example of using spatialised sound as a skill-based challenge
- Because it's ephemeral, sound has interplay with the idea of _memory_
- How can we make sound _challenging_?

## Input

- With a microphone we can use sound as a form of input
- Various karaoke-oriented games like [Singstar]()
- [GNILLEY]() is a direct and simple example of this
- [Sound Self]() as an example of abstract emotional sound production and visualisation

## Performance

- Performing music is an entire genre of games
- [Guitar Hero]() and [Rock Band]() are quintessential examples
- [Epic Sax Game]() is my own attempt at this
- How do we _evaluate_ sound performance? (Rhythm is a great fit with computation, frequency analysis is possible but difficult, ...)
- Performance is usually strictly musical, what about sound effects and dialog? (Become a Great Foley Artist in Just 60 Seconds?)
- [Dark Room Sex Game]() is an indirect performance of sound that points to the _intimacy_ it can create (particularly in the absence of a screen)

## Generative/Procedural

- Computation can produce music (most obviously through oscillator manipulation and sequencing sound samples)
- John Cage was preoccupied with the idea of a music of _chance operations_ in his compositions for the [Prepared Piano]() and the famous [4'33"](), he even used things like the [I Ching](https://en.wikipedia.org/wiki/Music_of_Changes)
- [Sound System I]() was my attempt to create 'natural' music in this way via a videogame physics engine
- [Sound System II]() was a continuation of this idea
- [Proteus]() remains a beautiful example of procedural landscape music

# Sound in Unity

- You can download the Sound Package of examples of some of the idea below from the [Sound Release Page](https://github.com/pippinbarr/cart415-2018/releases/tag/sound).

## The new AI Package

- The sound package is made on top of a new version of the AI package
- Most important difference: all tanks are based on a _BaseTank_ prefab that can be either a Human or AI player based on its setup (`TankManager.cs` is thus changed to reflect this, including an `isAI` checkbox and the option to put in a start AI state to determine AI behaviour)
- Idea was to make it much simpler to create new versions of the basic tank prefab and have it be able to be either human or AI without further work on prefabs

## Sound in the Editor

- Sound can only be heard if there is an __AudioListener__. It's usually attached to the camera by default. (This means that in the case of first-person or other moving cameras the sound can be spatial.)
- Actual sounds are represented by an __AudioClip__ which is literally a sound file in `mp3`, `wav`, etc. formats
- Sound is _played_ by an __AudioSource__ attached to a game object. An audio source has an assigned __AudioClip__ that it can play. We can add _filters_ to a source, change its _spatial_ parameters, and channel it to a specific _mixer_. (__examples in Sounds Package__)
- There is a thing called a __Reverb Zone__ in the editor which can denote specific areas of reverberation (potentially helpful to denote different materials)

## Sound and Scripting

- The most basic scripting command is to call `Play()` on an `AudioSource` to play the sound (which will then be heard by an Audio Listeners in the scene.
- As you might imagine, you can dynamically change properties on the `AudioSource` such as filters, 3D spatialisation, etc.
- A key question is _when_ to play a sound.
  - The Tanks! game plays sounds on specific events (charging a shot, firing, a shell exploding)
  - We can also play sounds based on events like `OnTriggerEnter` to have spatially triggered sounds (__example in Sounds Package__)
- Another question might be _which_ sound to play
  - You can explicitly set the `clip` property of an `AudioSource` in order to specify the sound file it should play and could choose this dynamically (__example in Sounds Package__)
- A further question might be getting sound _input_ through the microphone
  - Use something like this [Microphone Demo](https://github.com/patrickhimes/microphone-demo) to get access to the microphone (__example in Sounds Package__)
  - (Note: Updates in Unity mean that in the Sounds Package version the microphone Audio Source is routed to a mixer mixed down to be silent to avoid feedback loops in the audio! Also deleted a bunch of code relating to the guy's user-interface elements for his visualiser.)