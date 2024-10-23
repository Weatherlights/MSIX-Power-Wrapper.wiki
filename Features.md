The MSIX-Power-Wrapper includes many features which are documented in this section.

# Process

Process can be used to run a process. It is needed to run the wrapped application.
```
<Process>
  <Filename>[APPDIR]\mymainapp.exe</Filename>
  <WorkingDirectory>[APPDIR]</WorkingDirectory>
  <Arguments>myargument [ARGS]</Arguments>
</Process>
```
<table>
<tr><td>Filename</td><td>The path to the EXE file you would like to run. This file can be in your package or somewhere else on the filesystem.</td></tr>
<tr><td>WorkingDirectory</td><td>A path which specified the working directory of the application.</td></tr>
<tr><td>Arguments</td><td>The arguments that should be passed to the application.</td></tr>
</table>

# Virtual File (Copy file)

Virtual file is used to copy a file from one location to another. It is intended to be used to move initial configurations from the application folder to the user profile. You can use the variable [APPDIR] to reference the application directory and [APPDATA] to reference the users appdata folder.
```
<VirtualFile>
  <File>[APPDIR]\myconfig.ini</File>
  <Target>[APPDATA]\myconfig.ini</Target>
  <Overwrite>1</Overwrite>
</VirtualFile>
```

<table>
<tr><td>File</td><td>The file that you want to copy. You can use the variable `[APPDIR]` to reference the application directory.</td></tr>
<tr><td>Target</td><td>The target location to which you want to copy the file. Use the variable `[APPDATA]` to reference the users appdata folder</td></tr>
<tr><td>Overwrite</td><td>Should the file be overwritten if it already exists. Set this to 1 for enabled and 0 for disabled (Default is 0).</td></tr>
</table>

# Virtual Folder (Copy folder)

Virtual folder is used to copy a folder from one location to another. It is intended to be used to move initial configurations from the application folder to the user profile. You can use the variable [APPDIR] to reference the application directory and [APPDATA] to reference the users appdata folder.
```
<VirtualFolder>
  <Folder>[APPDIR]\MyFolder</Folder>
  <Target>[APPDATA]\MyFolder</Target>
</VirtualFolder>
```

<table>
<tr><td>Folder</td><td>The folder that you want to copy. You can use the variable `[APPDIR]` to reference the application directory.</td></tr>
<tr><td>Target</td><td>The target location to which you want to copy the folder. Use the variable `[APPDATA]` to reference the users appdata folder.</td></tr>
</table>

# Environment Variable

Environment variable can be used to set an environment variable before executing the main application. The application will honor the environment variable just like it would do a normal environment variable. The variable is not available to applications outside of the msix container.

```
  <EnvironmentVariable>
    <Name>MYENVVARIABLE</Name>
    <Value>[APPDIR]\PathToSomethingImportant.ini</Value>
  </EnvironmentVariable>
```
In this sample the application can access an environment variable called MYENVVARIABLE which contains the path to an ini file within the application folder. You can use variables for the name and the value.
<table>
<tr><td>Name</td><td>The name of the environment variable.</td></tr>
<tr><td>Value</td><td>The value of the environment variable.</td></tr>
</table>