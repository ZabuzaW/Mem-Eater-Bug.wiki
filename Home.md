# Getting started
* Integrate **Mem-Eater-Bug** into your project.
* Ensure the **JNA library** is correctly loaded to the APIs build path.
* Create an instance of the API by using _new MemEaterBug(...);_
 * There are several options to access a process, like the _exeFileName_ or a _windowName_.
 * Take a look into **SoliScorer.java** for more hints on how to use the Mem-Eater-Bug.

![SoliScorer]( http://i.imgur.com/SUocGxr.jpg)

# Troubleshooting
If you are unable to built the project, make sure you have loaded the JNA library correct.
* The library can be found in our folder _lib_. Make sure that both _jar-files_ are in the _build path_. Our **release candidates** usually already ensure this.