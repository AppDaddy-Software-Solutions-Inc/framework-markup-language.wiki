Guide Coming soon!

WIP

### Linux

How to download, compile, build and run the FML application on Linux.

This was done on Windows 11 running Ubuntu 20.04 through wsl2 with Flutter 3.3.10.

create a directory to download flutter or cd to one
`mkdir -p $HOME/Downloads && cd "$_"`

go to https://docs.flutter.dev/development/tools/sdk/releases?tab=linux and copy the link to the version you want then download with wget, example:
`wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.3.10-stable.tar.xz`

create a directory for applications or cd to one
`cd`
`mkdir -p $HOME/Applications && cd "$_"`

extract the files from downloads to your applications folder
`tar xfv $HOME/Downloads/$(ls -d $HOME/Downloads/flutter*.tar.xz | xargs basename)`

add the sdk path and update it
`cd`
`echo -e "\n# Flutter\nexport PATH=\$HOME/Applications/flutter/bin:\$PATH" >> $HOME/.bashrc`
`source $HOME/.bashrc`

ensure the flutter path works
`flutter --version`

determine what packages are needed for the linux toolchain
`flutter doctor`

we had to install the following
`apt install clang`
`apt install cmake`
`apt install ninja-build`
`apt install pkg-config`
`apt install libgtk-3-dev`

go to the applications folder
`cd Applications/`

download the project from git (this is the main branch, use any release you prefer)
`wget https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/archive/refs/heads/main.zip`

install unzip
`sudo apt-get install unzip`

unzip
`unzip main.zip`

remove the .zip
`rm main.zip`

open the flutter application folder
cd Flutter-Markup-Language-main/

build the application
`flutter build linux`

go to our release build
`cd build/linux/x64/release/bundle/`

finally, run the program: `./fml`