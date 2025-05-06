# 1 GraalVM Installing

## 1.1 Installation on Windows Platforms

Just set the `JAVA_HOME` environment variable to resolve to the GraalVM installation directory like the Jdk installation directory. GraalVM installation steps are the same as installing the Jdk.
But on Windows, native image requires Visual Studio and Microsft Visual C++ (MSVC). Use Visual Studio 2022 version 17.6.0 or later.

# 2 Project modification to adapt to GraalVM native compilation

## 2.1 GraalVM compilation instance with gradle

1. Gradle script configuration and navive compile

   I'm here to assume that you're using multi-module project structures, and there is only one main module.

   First, the graalvm plugin is introduced in the `build.gradle` file under the project.

   <img width="670" alt="image" src="https://github.com/user-attachments/assets/e64979a0-0778-4d08-8d4d-aa3dc9fd0d47" />

   