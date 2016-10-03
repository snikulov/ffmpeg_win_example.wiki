Download the "dev" and "shared" versions from (64 bit used in this example):
https://ffmpeg.zeranoe.com/builds/

Create an install directory (anywhere):
C:\ffmpeg

Copy the "bin" folder from the "shared" FFMPEG into "C:\ffmpeg".
Copy the "include" and "lib" folder from the "dev" FFMPEG into "C:\ffmpeg".
Add "C:\ffmpeg" to the system environment path.

Create directory for the git project (anywhere):
"C:\ffmpeg_win_example"

Open cmd.exe and cd into "C:\ffmpeg_win_example".
Run the following:
git clone --recurse-submodules https://github.com/snikulov/ffmpeg_win_example.git

Create a build directory for the cmake output:
"C:\ffmpeg_win_example\ffmpeg_win_example\build"

cd into "build" and run:
cmake .. -G"Visual Studio 14 2015 Win64"

Open the Visual Studio project that was built located:
"C:\ffmpeg_win_example\ffmpeg_win_example\build\vcffmpeg.sln"
Right-click the solution in the solution explorer and click "Build Solution".