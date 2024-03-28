Here are the steps needed to be taken in order to build openslide library (v3.4.2-huron) for Windows:

- You need linux/WSL with docker.

- Clone the openslide repo that contains the v3.4.2-huron modifications into a directory named `openslide-3.4.2-huron`.\
`git clone git@hdp-gitlab.hurondigitalpathology.com:mabdollahpour/openslide.git openslide-3.4.2-huron`

- Create the config files and tar up the repo.\
`cd openslide-3.4.2-huron`\
`autoreconf -i -f`\
`./configure`\
`make`\
`sudo make install`\
`make clean`\
`cd ..`\
`tar -cvf openslide-3.4.2-huron.tar.xz openslide-3.4.2-huron`

- Clone the Windows build scripts from the official repo and checkout the `v20220811` tag.\
`git clone https://github.com/openslide/openslide-bin.git`\
`cd openslide-bin`\
`git checkout tags/v20220811`

- Modify the `build.sh` file.\
`zlib_ver="1.2.12"` -> `zlib_ver="1.3.1"`\
`openslide_ver="3.4.1"` -> `openslide_ver="3.4.2-huron"`

- Build the docker image.\
`docker build -f Dockerfile.builder -t openslide-custom .`\
`cd ..`

- Copy the tar.\
`mkdir tar`\
`cp ../openslide-3.4.2-huron.tar.xz tar`

- Run the command to build.\
`docker run -ti --rm -v ${PWD}:/work -w /work openslide-custom ./build.sh -m64 -j8 bdist`

- There will be a zip file containing the build for windows. To verify you can use the `openslide-python` package (pointing to the custom build). It should recongnize our tiff image format.