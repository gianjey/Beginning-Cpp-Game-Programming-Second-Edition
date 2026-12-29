# Beginning C++ Game Programming - Second Edition

**English** | [Italiano](README.it.md)

## About this repository

This repository is a fork of [PacktPublishing/Beginning-Cpp-Game-Programming-Second-Edition](https://github.com/PacktPublishing/Beginning-Cpp-Game-Programming-Second-Edition), the companion code of the book *Beginning C++ Game Programming - Second Edition* by John Horton, published by Packt. The code is released under the MIT license (file `LICENSE`, copyright 2019 Packt). The fork does not change the code: it only adds this section and the Italian page `README.it.md`.

The book builds five games in C++ with the SFML library, and the repository follows it chapter by chapter: each folder holds the game as it is at the end of that chapter, with the images, fonts and sounds it loads. The chapter folders contain 164 `.cpp` and 116 `.h` files in all.

| Folders | Game | Content |
| --- | --- | --- |
| `Chapter01` – `Chapter05` | Timber | One source file, `Timber.cpp`, in two variants: `code` (1920×1080, full screen) and `low res` (960×540 window). Assets in `fonts`, `graphics` and `sound`. |
| `Chapter06` – `Chapter07` | Pong | `Pong.cpp` with the `Bat` class (chapter 6) and the `Ball` class (chapter 7). Source files only. |
| `Chapter08` – `Chapter13` | Zombie Arena | From 3 to 14 source files: `Player`, `CreateBackground`, `TextureHolder`, `Zombie`, `CreateHorde`, `Bullet`, `Pickup`. Assets in `graphics` and `sound`. |
| `Chapter14` – `Chapter18` | Thomas Was Late | An `Engine` class split over `Input.cpp`, `Update.cpp` and `Draw.cpp`, then `Thomas`, `Bob`, `LevelManager`, `HUD`, `SoundManager` and `ParticleSystem`. Four level files in `levels`, a vertex shader and a fragment shader in `shaders`. |
| `Chapter19`, `Chapter20-22` | Space Invaders ++ | 36 source files in chapter 19 (screens, UI panels, input handlers, `SoundEngine`) and 76 in chapters 20-22, which add `GameObject` with its components (transform, graphics, update, collider), `LevelManager`, `PlayModeObjectLoader` and `PhysicsEnginePlayMode`. The level is in `world/level1`. |

`Runnable Games` contains Windows executables of the five games, 20 `.exe` files in all, with the SFML DLLs and the assets beside them. Timber, Zombie Arena and Thomas Was Late have one executable per chapter (for the last two, the chapter numbers in the file names do not match the chapter folders of this repository); Timber and Zombie Arena also have an "Enhanced Version". The Pong and Space Invaders folders also hold build output (`.obj`, `.pdb`, `.ilk`).

The repository has no Visual Studio solution or project files, only sources and assets. The original README below lists the required software: Visual Studio Community 2019 and SFML.

**Change in this fork, 29 December 2026.** `Chapter11/code/TextureHolder.h` was an empty file in the original repository, so that chapter could not compile. It is now a copy of the header of chapter 12, whose `TextureHolder.cpp` is identical to chapter 11's.

**Build check, 29 December 2026.** The 25 folders that hold a program (`code` and `low res` in chapters 1 to 5, then one per chapter up to `Chapter20-22`) were compiled in a copy of the repository, each with all its `.cpp` files, using the Visual Studio 2026 command-line compiler (MSVC 14.52, x64, `/std:c++17 /EHsc /MD /W3`) and the official SFML 2.5.1 package for Visual C++ 15 (64-bit), linking `sfml-graphics`, `sfml-window`, `sfml-system`, `sfml-audio` and `sfml-network`. All 25 compile and link without errors, chapter 11 included, with 519 warnings in all, nearly all of them conversions between numeric types. Two warnings point at likely defects in the original code, left as they are: `populateEmitters` in chapters 17 and 18 calls `vSoundEmitters.empty()` where the comment says the vector is to be emptied, and `GameObject::getEncompassingRectCollider` in `Chapter20-22` returns no value when the object has no collider. The programs were not started.

---

<a href="https://www.packtpub.com/game-development/beginning-c-20-game-programming-second-edition?utm_source=github&utm_medium=repository&utm_campaign=9781838648572"><img src="https://www.packtpub.com/media/catalog/product/cache/4cdce5a811acc0d2926d7f857dceb83b/9/7/9781838648572-original.png" alt="Beginning C++ Game Programming - Second Edition" height="256px" align="right"></a>

This is the code repository for [Beginning C++ Game Programming - Second Edition](https://www.packtpub.com/game-development/beginning-c-20-game-programming-second-edition?utm_source=github&utm_medium=repository&utm_campaign=9781838648572), published by Packt.

**Learn to program with C++ by building fun games**

## What is this book about?
The second edition of Beginning C++ Game Programming is updated and improved to include the latest features of Visual Studio 2019, SFML, and modern C++ programming techniques. With this book, you’ll get a fun introduction to game programming by building five fully playable games of increasing complexity. You’ll learn to build clones of popular games such as Timberman, Pong, a Zombie survival shooter, a coop puzzle platformer and Space Invaders.

This book covers the following exciting features: 
* Set up your game development project in Visual Studio 2019 and explore C++ libraries such as SFML
* Explore C++ OOP by building a Pong game
* Understand core game concepts such as game animation, game physics, collision detection, scorekeeping, and game sound
* Use classes, inheritance, and references to spawn and control thousands of enemies and shoot rapid-fire machine guns
* Add advanced features to your game using pointers, references, and the STL
* Scale and reuse your game code by learning modern game programming design patterns

If you feel this book is for you, get your [copy](https://www.amazon.com/dp/1838648577) today!

<a href="https://www.packtpub.com/?utm_source=github&utm_medium=banner&utm_campaign=GitHubBanner"><img src="https://raw.githubusercontent.com/PacktPublishing/GitHub/master/GitHub.png" alt="https://www.packtpub.com/" border="5" /></a>

## Instructions and Navigations
All of the code is organized into folders. For example, Chapter02.

The code will look like the following:
```
int main()
{
    return 0;
}
```

**Following is what you need for this book:**
This book is perfect for you if you have no C++ programming knowledge, you need a beginner-level refresher course, or you want to learn how to build games or just use games as an engaging way to learn C++. Whether you aspire to publish a game (perhaps on Steam) or just want to impress friends with your creations, you’ll find this book useful.	

With the following software and hardware list you can run all code files present in the book (Chapter 1-22).

### Software and Hardware List

| Chapter  | Software required                   | OS required                        |
| -------- | ------------------------------------| -----------------------------------|
| 1-22     | Visual Studio Community 2019        | Windows (Optional: Mac/Linux with proper configuration) |
| 1-22     | SFML                                | Windows (Optional: Mac/Linux with proper configuration) |

We also provide a PDF file that has color images of the screenshots/diagrams used in this book. [Click here to download it](https://static.packt-cdn.com/downloads/9781838648572_ColorImages.pdf).

## Errata
* Page 134 (line 6) **Draw the line** _should be_ Draw the line  (Please note this isn't in BOLD)
* Page 92 (line 14 from the top) **Now draw the insect** _should be_ **Draw the insect** 
* Page 532 (GameObject code block) **m_UpdateComponent = new UFOUpdateComponentComponent();** _should be_ **m_UpdateComponent = new UFOUpdateComponent();**

### Related products <Other books you may enjoy>
* C++ Game Development By Example [[Packt]](https://www.packtpub.com/web-development/c-game-development-example?utm_source=github&utm_medium=repository&utm_campaign=9781789535303) [[Amazon]](https://www.amazon.com/dp/1789535301)

* Hands-On Deep Learning for Games [[Packt]](https://www.packtpub.com/game-development/hands-deep-learning-games?utm_source=github&utm_medium=repository&utm_campaign=9781788994071) [[Amazon]](https://www.amazon.com/dp/1788994078)

## Get to Know the Author
**John Horton** is a programming and gaming enthusiast based in the UK. He has a passion for writing apps, games, books, and blog articles. He is the founder of Game Code School.

## Other books by the authors
* [Android Programming with Kotlin for Beginners](https://www.packtpub.com/application-development/android-programming-kotlin-beginners?utm_source=github&utm_medium=repository&utm_campaign=9781789615401)
* [Android Programming for Beginners - Second Edition](https://www.packtpub.com/application-development/android-programming-beginners-second-edition?utm_source=github&utm_medium=repository&utm_campaign=9781789538502)
* [Learning Java by Building Android Games - Second Edition](https://www.packtpub.com/game-development/learning-java-building-android-games-second-edition?utm_source=github&utm_medium=repository&utm_campaign=9781788839150)

### Suggestions and Feedback
[Click here](https://docs.google.com/forms/d/e/1FAIpQLSdy7dATC6QmEL81FIUuymZ0Wy9vH1jHkvpY57OiMeKGqib_Ow/viewform) if you have any feedback or suggestions.
