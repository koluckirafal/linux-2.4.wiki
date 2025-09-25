Welcome to the linux-2.4 wiki!

## How to quickly compile kernel
Assuming conventional x86_64 Linux box:

1. Install Docker and Git
2. Clone repository and `git checkout` branch/tag/commit you want to compile
3. Run Debian sarge container (has GCC 3.3 and available Docker image is 32-bit). Replace `~/code/amithlon` with your working directory, where you've cloned the repository.
```
$ docker run -it -v ~/code/amithlon:/tmp/amithlon debian/eol:sarge-slim
```
4. Install dependencies
```
# apt-get update && apt-get install build-essential
```
5. Go to your Linux repo and compile the kernel
```
cd /tmp/amithlon/linux-2.4
make ARCH=i386 oldconfig
make ARCH=i386 -j8
```