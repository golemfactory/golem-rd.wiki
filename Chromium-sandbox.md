### Introduction

Sandbox is a C++ library developed as part of the Chromium web browser. It allows the creation of 'sandboxed' processes which execute in a very limited environment. The aim of this research was to establish whether it is a viable replacement for Docker as an execution environment for Golem tasks.

### Sources

* [Sandbox (Windows)](https://chromium.googlesource.com/chromium/src/+/master/docs/design/sandbox.md)
* [Sandbox FAQ](https://chromium.googlesource.com/chromium/src/+/master/docs/design/sandbox_faq.md)
* [Linux Sandboxing](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_sandboxing.md)
* [Linux Sandbox IPC](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_sandbox_ipc.md)
* [OSX Sandboxing Design](http://dev.chromium.org/developers/design-documents/sandbox/osx-sandboxing-design)
* [Using the Google Chrome Sandbox](https://stackoverflow.com/questions/1590337/using-the-google-chrome-sandbox) (Stackoverflow, *deprecated*)
* [Source code](https://github.com/chromium/chromium/tree/master/sandbox/)

### Assessment

#### Pros:
:+1: Supports Linux, Windows, and OSX.  
:+1: Is actively maintained by Chromium security team.  
:+1: Seems to work (at least in Chromium).

#### Cons:
:-1: No developer documentation (API reference, tutorials, etc.).  
:-1: Cannot execute arbitrary code in a sandbox. The program needs to call the library explicitly to lock down itself.  
:-1: The API is not consistent across operating systems.  
:-1: No option to limit resources such as CPU or RAM.  
:-1: No proper release channel (sandbox is actually a module in Chromium rather than a library).

### Conclusion

Chromium sandbox **does not seem to be useful** for Golem project. Using it would require a substantial effort due to lack of documentation and community support (only **one** related topic on stackoverflow, 8 years old) while the provided functionality could not be considered satisfactory. Official FAQ states that _"the main thing to keep in mind is that you should only sandbox code that you fully control or that you fully understand. Sandboxing third-party code can be very difficult."_ This doesn't look promising at all.