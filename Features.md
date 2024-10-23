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
