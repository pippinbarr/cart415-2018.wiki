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

# Fixes for Unity Issues

- TANKS! Tutorial Particle Issue
  - You may have noticed that, after diligently following the TANKS! tutorial and implementing the tank object into the game, the twin smoke particle systems under the tank's wheels don't emit anything when the tank is moving straight forward; only when it is turning. This is apparently due to a change in Unity 5.5.0, where Particle Systems attached to rigidbodies now use the velocity from the Rigidbody to function, instead of it just being done automatically when the rigidbody moves (as I understand it). While there doesn't appear to be definitive, elegant solution to this (admittedly) small problem, if you want to see some of the solutions people have come up with to deal with this problem, see the links below:
  - https://answers.unity.com/questions/1292520/tanks-tutorial-dust-trails-not-emitted-on-moveposi.html
  - https://answers.unity.com/questions/1280616/tank-game-tutorial-particles-only-appear-while-tur.html