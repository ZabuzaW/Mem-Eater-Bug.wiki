# Getting started
* Integrate **Mem-Eater-Bug** into your project.
* Ensure the **libraries** are correctly loaded to the APIs build path.
* Create an instance of the API by using _new MemEaterBug(...)_
    * There are several ways to access a process, like the _exeFileName_ or a _windowName_.
    * Take a look into the example package for more hints on how to use Mem-Eater-Bug.

# General procedure
* Create an instance of a Mem-Eater-Bug that is linked to the process you are trying to interact with. There are several methods to find a process.
    * The process id
    * The name of the process exe-File
    * A window name of the process
    * The process window class name
* Hook up to the process by using _hookProcess()_
* Interact with the process
* Unhook from the process by using _unhookProcess()_

# Memory manipulation
Mem-Eater-Bug is able to read from and write to the **memory of a hooked process**. An example can be found in  _examples/SoliScorer.java_.

![SoliScorer](http://i.imgur.com/SUocGxr.jpg)

For reading and writing process memory you need to know an **address** and its **offsets** to the base address.
* Those are found using a **Memory Reader** like _CheatEngine_

The procedure then is as follows.
* Get the MemManipulator using _memEaterBug.getMemManipulator()_
* Find the base address using _memManipulator.getBaseAddress()_
* Add your base offset and find your dynamic address using _memManipulator.findDynAddress(offsets, startingAddress)_
* Then simply read or write using the provided methods, for example _memManipulator.readInt(dynamicAddress)_ or _memManipulator.writeInt(dynamicAddress, value)_

# Code Injection
Mem-Eater-Bug is able to **inject code** into its hooked process, for example a _jar-_ or _dll-File_. Injected code shares the same heap as the target process as it gets loaded into the targets context at runtime. Thus it is able to also **manipulate** the targets code, for example hooking a custom subroutine to a method of the target. An example can be found in _examples/SpaceInvadersInjector.java_.

![SpaceInvadersInjection](http://file1.npage.de/005000/36/bilder/spaceinvadersinjection_compact.png)

The procedure is as follows.
* Get the Injector using _memEaterBug.getInjector()_
* Inject your agent into the hooked process by using the provided methods, for example _injector.injectJarIntoJar(pathToAgent)_

So all in all you need a **target process** to inject code into, for example a jar-File. Then the **code to inject**, known as agent, for example a jar-File. And a **program that injects**, i.e. hooks the _Mem-Eater-Bug_ to the target and uses the _Injector_ to inject the agent into the target.

If injecting a jar-File into a process, the jar must specify the _Agent-Class_ key in its manifest. This key points to a class that implements an _agentmain_-method. This method is the entry point for classes that are loaded at runtime by the _Injector_. An example jar-File can be seen in _res/examples/SpaceInvadersInjection.jar_ while the targeted process is _res/examples/SpaceInvaders.jar_, taken from [spaceinvaders-101-java](https://github.com/marcliberatore/spaceinvaders-101-java).

At this point you can either specify your own _agentmain_-method or use our class _Injection_. This class is such an _Agent-Class_ and it is able to create an instance of a given custom _Thread_ object.
The procedure is as follows.
* Create a class which extends from _Thread_, its constructor will be called by _Injection_. If you also pass arguments then it will try to call a constructor which accepts a _String_.
* Pack your custom _Thread_ and the _Injection-Class_ into a _jar_ and point the _Agent-Class_ key in its manifest to the _Injection-Class_.
* Inject the _jar_ into the hooked process by _injector.injectJarIntoJar(pathToAgent, threadClassName)_
* The _Injector_ calls the _agentmain-method_ of _Injection_. _Injection_ creates an instance of your _Thread_ object and _starts_ it.

The mentioned example _res/examples/SpaceInvadersInjection.jar_ makes use of our _Injection-Class_. After injection, it adds an _Overlay-Panel_ to the **Swing-Game** _SpaceInvaders_. The overlay displays information about remaining aliens, which is not accessible by default. The routine makes the **private game value** accessible by using the _Reflection API_.

![SpaceInvadersInjectionShowcase](http://file1.npage.de/005000/36/bilder/spaceinvadersinjection_showcase.png)

# Remarks
Mem-Eater-Bug only works on Windows operating systems as it uses the Windows API. It should easily handle 32-bit and 64-bit architectures, however there may be some issues when accessing 32-bit processes on 64-bit architectures. For proper execution one should use a 32-bit Java Runtime Environment in this case. It can be installed in parallel to a 64-bit JRE.

# Troubleshooting
If you are unable to built the project, make sure you have loaded the libraries correct.
* The **JNA library** can be found in our folder _lib_. It consists of two _jar-files_ that both need to be in the _build path_.
* The **Tool library** is part of the JDK, but not in the _build path_ by default. You can either use the original _tool.jar_ or ours from the folder _lib_.
* The _Injector_ needs to load the **Attach library** at runtime. You need to ensure that it is located inside a path contained by the system property _java.library.path_. In general you can just copy the _attach.dll_ to _/Windows/System32_ as this folder is contained in the property. The library _attach.dll_ is part of the JDK, you can either use the original file or ours from the folder _lib_.

If you get **IllegalArgumentException** at construction of Mem-Eater-Bug, make sure that you are trying to access the process with the correct names, for example the correct _exeFileName_. You may check this using the _TaskManager_, a _WindowSpy_ or similar tools.

When encountering **Win32Exceptions** the Windows API has thrown an exception. Most of the time they are related to wrong file type conversions and wrong byte computations. Make sure that you have the correct addresses, offsets and are running on a JRE with the same architecture than the process you are interacting with.