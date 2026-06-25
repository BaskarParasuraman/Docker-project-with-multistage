# Multi Stage Docker Build

This is the Demo project for Multi stage docker build.

In this project i have executed a simple calculator application using go lang with multi stage and without multi stage.

Below i have attached the screenchot of difference between with and without multistage. When i use multi stage the docker image size is much lesser than without multistage image.

<img width="947" height="147" alt="Screenshot 2026-06-25 105134" src="https://github.com/user-attachments/assets/07c05e09-efe6-478f-8ff9-f499a191f0f8" />

The main purpose of choosing a golang based applciation to demostrate this example is golang is a statically-typed programming language that does not require a runtime in the traditional sense. Unlike dynamically-typed languages like Python, Ruby, and JavaScript, which rely on a runtime environment to execute their code, Go compiles directly to machine code, which can then be executed directly by the operating system.

So the real advantage of multi stage docker build and distro less images can be understand with a drastic decrease in the Image size.
