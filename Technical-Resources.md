This is a place to list generally excellent resources for learning Unity, figuring out how to do neat stuff, and so forth. __Please contribute!__

# Tutorials

- [Unity Learn | Tutorials](https://unity3d.com/learn/tutorials/)
  - Official Unity page of tutorials (includes the TANKS! tutorial and many, many more subjects)
- [Catlike Coding | Unity C# Tutorials](http://catlikecoding.com/unity/tutorials/)
  - Some excellent project-based tutorials here, leads up to some quite complex stuff
- [Ray Wenderlich | Unity](https://www.raywenderlich.com/category/unity)
  - Solid set of project-based tutorials
- [Video Tutorial on How to use GitHub with Unity](https://www.youtube.com/watch?v=qpXxcvS-g3g)
  - Straightforward and as the title says.

# Documentation

- [Unity | Manual](https://docs.unity3d.com/)
  - RTFM? Reading the manual is an _amazing_ way to see what Unity is capable of (a little dry, yes, but amazing)
- [Unity | Scripting Reference](https://docs.unity3d.com/ScriptReference/)
  - The Unity API in all its glory

# Thoughts on modifying the base Tanks! project

- An issue with creating experimental variations of the base Tanks! game is that you might end up wanting to change core _prefabs_ and _scripts_ that the game uses.
- That works out fine for a single variation, but if you then want to make another one, you run into the problem that you've altered the prefab/script and need to change it again in a different way that breaks your previous version
- The approaches to this I (Pippin) have been using so far are:
  - Each new variation should be in a new scene (hopefully that's obvious)
  - When you want to alter a prefab for your variation (say you're adding headlights to the tank) you should _duplicate_ the prefab in the Assets of the project, give it a sensible name, change it as desired, and then _replace references to the original prefab in that scene_ with your new prefab (e.g. if you change the Tank then you should replace the Tank Prefab slot in the Game Manager in the scene)
  - With scripting the "simplest" option is to new script that _inherits_ from the script you're modifying. So if you want to change TankShooting.cs for example, you should create a new script (NewTankShooting.cs, say) that is a subclass of TankShooting (instead of MonoBehaviour). This will mean you can replace the TankShooting script on a new Tank prefab with NewTankShooting without it complaining it's the wrong kind of thing.
  - In order to actually add/change functionality in NewTankShooting you'll need to be able to _override_ the methods of TankShooting.cs, so you'll need to mark methods you want to be able to override in the _original_ TankShooting.cs as "protected virtual" and then add them into your NewTankShooting.cs as "protected override" in order to override them.
  - If that makes no sense, take a look at examples in the tankses codebase, for example here is the original [TankMovement.cs](https://github.com/pippinbarr/tankses/blob/experiments-light/Assets/Scripts/Tank/TankMovement.cs) which is modified so I could change the Start() and FixedUpdate() methods in [HeadlightsTankMovement.cs](https://github.com/pippinbarr/tankses/blob/experiments-light/Assets/Scripts/Tank/HeadlightsTankMovement.cs)
  - Those changes meant I could create a HeadlightsTank prefab (duplicated version of the original) and replace its TankMovement script with a HeadlightsTankMovement script to have it work in the game.
  - Note that the AI tanks complicate this (you'd need to create duplicate prefabs for each of them too if you wanted, say, HeadlightsAIChaser)

# Fixes for Unity Issues

## TANKS! Tutorial Particle Issue

You may have noticed that, after diligently following the TANKS! tutorial and implementing the tank object into the game, the twin smoke particle systems under the tank's wheels don't emit anything when the tank is moving straight forward; only when it is turning. This is apparently due to a change in Unity 5.5.0, where Particle Systems attached to rigidbodies now use the velocity from the Rigidbody to function, instead of it just being done automatically when the rigidbody moves (as I understand it). While there doesn't appear to be definitive, elegant solution to this (admittedly) small problem, if you want to see some of the solutions people have come up with to deal with this problem, see the links below:

- https://answers.unity.com/questions/1292520/tanks-tutorial-dust-trails-not-emitted-on-moveposi.html
- https://answers.unity.com/questions/1280616/tank-game-tutorial-particles-only-appear-while-tur.html

## TANKS! AI non-physics

The default settings for the AI tutorial is to have the tanks' rigidbodies set to be _kinematic_ which means they can't be affected by physics (such as the explosion of a shell).

Technically there's meant to be an issue with having a non-kinematic rigidbody alongside a NavMeshAgent, but I've found that setting the AI tank prefabs to be _not kinematic_ along with adding _drag_ to the rigidbody (I'm currently using 2.0f for drag and 100.0f for angular drag - e.g. no angular force applied at all basically) to be pretty effective.

There may be problematic edge cases, but currently the behaviour looks nice.