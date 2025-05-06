# 1 GraalVM Installing

## 1.1 Installation on Windows Platforms

Just set the `JAVA_HOME` environment variable to resolve to the GraalVM installation directory like the Jdk installation directory. GraalVM installation steps are the same as installing the Jdk.
But on Windows, native image requires Visual Studio and Microsft Visual C++ (MSVC). Use Visual Studio 2022 version 17.6.0 or later.

# 2 Project modification to adapt to GraalVM native compilation

## 2.1 GraalVM compilation instance with gradle

1. Gradle script configuration and navive compile

   I'm here to assume that you're using multi-module project structures, and there is only one main module.

   First, the graalvm plugin is introduced in the `build.gradle` file under the project.

   To avoid potential unknown issues, it is recommended to use the latest official version of GraalVM (0.10.6 at the time of document creation).

   <img width="670" alt="image" src="https://github.com/user-attachments/assets/e64979a0-0778-4d08-8d4d-aa3dc9fd0d47" />

   There is a premise before executing native compile that you can configure modules in the order in the settings.gradle. Arrange the modules in the order of their references being placed before the ones that are referenced. Such as:

   `include('common','server')`

   Finally run native compile under the main module.

2. Resources config

   When using Graalvm to compile a Java project into a native image, files in the resources directory may sometimes not be correctly recognized and included in the image, requiring manual configuration. This document provides two configuration methods: using resource-config.json for Graalvm native configuration and using Spring Boot @Hint annotations for configuration.

   2.1 The resource-config.json configuration method requires creating a `/META-INF/native-image/resource-config.json` file in the resources directory of the main module. The following configuration should be written into this file. During the native compilation process the configuration ensures that all files in the resoures directories of all modules are included in the native image.