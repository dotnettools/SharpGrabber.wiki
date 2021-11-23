<img src="https://raw.githubusercontent.com/dotnettools/SharpGrabber/master/assets/blackwidow-logo-text.png" alt="SharpGrabber" height="128" />

# Introduction
BlackWidow is a .NET library based on SharpGrabber. Rather than relying on .NET assemblies, BlackWidow executes scripts written specifically for grabbing.

## Why use BlackWidow?
BlackWidow gives you the following advantages over the traditional NuGet package approach:

- **Always Up-to-date:** The scripts are always kept up-to-date at runtime; so the functionality of the host application won't break as the sources change - at least not for long!
- **ECMAScript Support:** Supports JavaScript/ECMAScript out of the box.
- **Easy Maintenance:** *JavaScript* is darn easy to write and understand! This helps contributors to quickly write new grabbers or fix the existing ones.
- **Secure**: The scripts are executed in a sandbox environment, and they only have access to what the BlackWidow API exposes to them.
- **Highly Customizable:** Almost everything is open for extension or replacement. Make new script interpreters, custom grabber repositories, or roll out your own interpreter APIs

## How does it work?

To understand how BlackWidow works, first we need to introduce *Grabber Repositories*.
A **Grabber Repository** is a collection of scripts written specifically for grabbing, each with its own identifier, version information and metadata. Grabber Repositories store and read from various sources; such as local disk, GitHub repository etc.

The BlackWidow library provides a service that takes two repositories, a local one, and a remote one. Since grabbers are always loaded locally, the service tries to download new scripts from the remote repository and save them locally. It also watches the local repository for changes, and whenever a script is added or changed, it reads the JavaScript files. After loading them into memory, they are registered as implementations of `IGrabber`.

# Installation

Install the <a href="https://www.nuget.org/packages/SharpGrabber.BlackWidow/">NuGet</a> package.
```powershell
Install-Package SharpGrabber.BlackWidow -Version 1.0.1
```

# Usage
*WIP*