> Note: If you are building from source, you are mostly on your own. I have very limited time to debug environment differences/package differences between what I have and what you may have. I'm not a nodejs/grunt etc expert and stuff seems to change all the time.


The desktop binaries you download from my GitHub page are made with electron. I use a mac. The instructions here however are for ubuntu (chances are more folks will be using some variant of linux to try and compile instead of a mac, so that's why) -- you might need to adapt it to whatever you are using.

**Step 1: Get the right versions of Node JS, npm and all that**
<a name="dontforget" /a>
You also need to make sure you have a `node` soft link that when invoked calls nodejs. It seems ubuntu has another package called node, which is not nodejs. When you install nodejs in ubuntu, it is called `nodejs`. Well, that won't work with electron. You need to make it `node`. There may be better solutions to this, I didn't have time to explore. If you don't want to remove "node" I suppose you could link nodejs to node in another path and give it priority during install, and other such tricks.

What I found out was Ubuntu comes with some really old nodeJS version. Here are the steps I did:

```
sudo apt-get --purge remove node
sudo apt-get --purge remove nodejs
sudo apt-get install nodejs
sudo apt-get install npm
sudo npm install -g n
sudo n stable
sudo ln -sf /usr/local/n/versions/node/6.6.0/bin/node node # replace 6.6.0 with the version that was fetched
```

At the end of this process you'll have an updated node version. Do a `node --version` from the terminal to make sure its reporting the correct version.

**Step 2: Install electron and asar**

You now need to install electron and some other tools

```
sudo npm install -g electron
sudo npm install -g asar
```
Make sure you did this right (with -g)
```
pp@ubuntu:~/fiddle/zmNinja/zmNinja-linux64bit$ which electron
/usr/local/bin/electron
pp@ubuntu:~/fiddle/zmNinja/zmNinja-linux64bit$ which electron
/usr/local/bin/electron
```

Note: [@PartialVolume](https://github.com/PartialVolume) noted that in his Kubuntu system, these links were not created and he manually had to do:
```
# replace 6.6.0 with your installed version
sudo ln -s /usr/local/n/versions/node/6.6.0/bin/asar /usr/local/bin/asar
sudo ln -s /usr/local/n/versions/node/6.6.0/lib/node_modules/electron/cli.js /usr/local/bin/electron
```

(Electron is the application shell that creates an "executable" out of zmNinja and [asar](https://github.com/electron/asar) is used by my `make_desktop.sh` script to pack zmNinja into an archive that electron loads up (not necessary, but cleaner) 

**Step 3: Get zmNinja source and set it up to be able to generate desktop binaries**

Let's assume your base directory for building is `~/zmninja-src`
```
cd ~/zmninja-src
git clone --depth 1 https://github.com/pliablepixels/zmNinja 
```

when you checkout zmNinja code, you'll find a script called `make_desktop.sh`. This is the script that builds desktop binaries for all platforms. This script expects electron binaries to be present before it starts. It also expects them to be named correctly (more on this later)

In our example, we are building on a linux-64 bit system, so:

Now you need to get the electron binary for your platform. Visit  [the electron binary release page](https://github.com/electron/electron/releases) and download the right version. In my case:

(Refer to [this part](#otherbins) if you are building for another desktop platform and replace `-linux-x64` with that platform version)
```
mkdir zmNinja-linux64bit 
cd zmNinja-linux64bit
wget https://github.com/electron/electron/releases/download/v1.4.1/electron-v1.4.1-linux-x64.zip
unzip electron-v1.4.1-linux-x64.zip 
rm  electron-v1.4.1-linux-x64.zip 
mv electron zmNinja
cd ../zmNinja
```

At this stage, your directory structure should look like
```
zmninja-src
   |---zmNinja
   |---zmNinja-linux64bit
```
**Do NOT** put this zmNinja-linux-64bit folder inside zmNinja. They need to be peer-directories like above. Bad things will happen if you do it. Like, maybe, Superman will die. Oh wait, he probably already did in the latest idiotic Superman vs. Batman movie. Okay, other bad things. 

<a name="otherbins"></a>
If you are building for other platforms, then you should have downloaded the correct binaries for that platform and the directory name would be one of 
* `zmNinja-linux32bit` - Linux 32bit
* `zmNinja-linux64bit`  - Linux 64bit
* `zmNinja-linuxarm` - Linux ARM
* `zmNinja-mac.app`  - MacOS
* `zmNinja-win32bit` - Win32
* `zmNinja-win64bit` - Win64

**Step 4: Cross your fingers and build**
```
cd zmNinja
./make_desktop.sh
```
If you see many errors like `Recursive process.nextTick detected` followed by `Range error`, you weren't paying attention in [Step 1](#dontforget) where I asked you to upgrade node version.

If this exits without errors, you'll be able to run zmNinja by executing to `~/zmninja-src/zmNinja-linux64but/zmninja`

**Subsequent builds**

Hack, change stuff, and simply invoke `./make_desktop.sh` and you should find an updated version in the above directory. Make sure you are inside the zmNinja directory when invoking `make_desktop.sh` -> don't call it from another directory.

**Debugging**

When you double click zmNinja, you won't be able to see developer consoles for logs. To be able to do that 
```
electron ~/zmninja-src/zmNinja-linux64bit/resources/app.asar
```
And you'll see a menu option at the top to launch developer console.

Enjoy.