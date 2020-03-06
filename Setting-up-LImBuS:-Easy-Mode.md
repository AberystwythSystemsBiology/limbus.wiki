If you are looking to set up LImBuS on a local machine, the easiest way to do this is by using the ```Dockerfile``` provided in the repository. As I understand that not everybody would have used containerisation before, I will begin this guide by first providing an introduction to the paradigm.

## What is a container?

A container is a means of bundling up all of the libraries and runtimes required by an application in order to run without having to worry about versioning or underlying operating system. You're probably thinking to yourself "wow, great! I don't have to do a single thing!" - but that sadly isn't the case. Due to the immutable nature of a container, you're going to have to set up your configuration beforehand - so a bit of work is required on your end in order to get started.

## How can I set this up?

The LImBuS container build script...