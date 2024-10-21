Welcome to the MSIX-Power-Wrapper wiki!

## What is the MSIX-Power-Wrapper?
The MSIX-Power-Wrapper is a small exe tool that can be used to bootstrap the application launch in MSIX files. It provides several features to enhance the experience of repackaged desktop apps within an MSIX package.


## How is the tool used?
You simply download the MSIX-Power-Wrapper EXE file and rename it to something that fits the use-case of your application. You then place an empty textfile with the same name as your EXE file (including the extension) and add the extension wrunconfig. This is your configuration for the wrapper and should be used to configure the bootstrap process. So a deployment may look like this:
- myappwrapper.exe
- myappwrapper.exe.wrunconfig
The myappwrapper.exe will look out for the wrunconfig file and load it when it is present.
