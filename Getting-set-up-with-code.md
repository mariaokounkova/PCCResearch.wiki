## Setting up ssh keys

To set up your ssh, following [the instructions here](https://github.com/sxs-collaboration/spec/wiki/Configure-your-secure-shell) for "Create your keypair" and "Share your public key" (stop at "Configuring ssh", which we'll do after we've discussed vim. 

## Vim tutorial

Before we ssh into wheeler, we'll need to edit our `.ssh/config` file. To edit files from the terminal, the easiest program to use is `vim`, which should be available on macs with xtools, and can be [added to windows](https://www.vim.org/download.php). 

[Here is a wonderful tutorial to get you started with vim](https://www.openvim.com/)

In terms of the commands we need to know, 
* `vim file_name` will open a file in vim
* Pressing `i` will get you into "INSERT" mode, where you can edit text (moving around with the arrow keys to start)
* Hitting `esc + : + w` will save your work get you our of "INSERT" mode and into "READ" mode. 
* `esc + : + x` will quit with saving the file
* `esc + : + q` will just quit
* `esc + : + q : !` will quit and not save your edits

Then there are more advanced commands, [available here](https://vim.rtorr.com/)

## Editing your `.ssh/config`

Once you're comfortable with `vim`, let's edit our ssh configuration. From your home directory on your computer, do 

```vim .ssh/config```

which will either open an existing file, or make a new file if there isn't one. 

Then we'll want to add the following to the top of the file:

```
Host *
  ServerAliveInterval 300
  ForwardX11 yes
  ForwardAgent yes
  XAuthLocation /opt/X11/bin/xauth
```

which will forward X11 and our ssh agent to computers that we log into. Below that, add a section for wheeler (the SXS cluster), with 

```
Host wheeler
  HostName wheeler.caltech.edu
  User mokounko
```

where you replace `mokounko` with your username on wheeler. Your file should then look like

```
Host *
  ServerAliveInterval 300
  ForwardX11 yes
  ForwardAgent yes
  XAuthLocation /opt/X11/bin/xauth

Host wheeler
  HostName wheeler.caltech.edu
  User mokounko
```

perhaps with additional entries for other computers you may be logging into. 

## Logging into wheeler

[Here is some information ](https://github.com/sxs-collaboration/WelcomeToSXS/wiki/Computing-Resources) about wheeler, the SXS cluster!

Once you have set up your `.ssh/config`, we can log into wheeler. Before doing this, you may need to setup your agent, calling

```ssh-add```

from the terminal, where the password it prompts you to enter is the one you used when setting up your ssh keys. Then, you should be able to do 

```ssh wheeler```

to log into wheeler (this may take a minute)! 

## Setting up the SpEC code

The numerical relativity code we'll use for our projects is called SpEC ([here's the full wiki for SpEC](https://github.com/sxs-collaboration/WelcomeToSXS/wiki/SpEC), and you can checkout, compile, and run the latest version on wheeler using a subset of the instructions [here](https://github.com/sxs-collaboration/spec/wiki/New-to-SpEC). 

* On wheeler, [follow these instructions to get the SpEC source code](https://github.com/sxs-collaboration/spec/wiki/Clone-SpEC)

* Next, [follow these instructions](https://github.com/sxs-collaboration/spec/wiki/Building-SpEC) to compile SpEC, but pause before you do `make parallel`! 

For the `.SpEC` file creation, make a `.SpEC` file in your home directory on wheeler, with the text:

```
UseMakeColors = yes;
TensorYlmDataBaseDir = /panfs/ds09/sxs/mokounko/.TensorYlmDB;
EmailAddresses = m.okounkova@gmail.com;
MaxMakeThreads = 24;
```
replacing `mokounko` with your username and putting in your email. 

When compiling SpEC and running tests, it's best to do it on an interactive node, so that you're not clogging up the head node of the cluster. You can get a 24 processor node for 120 minutes by running the command

```srun -p debug -N 1 --ntasks-per-node=24 -t 120 --pty /bin/bash```

which will change you from being logged into `username@wheeler` to `username@wheelerxxx` where `xxx` is the number corresponding to the node you're now on. Now you have your own node on which to compile and test the code! If you need to quit the node, type `exit`, which will end your session. 

* Then [finish following these instructions](https://github.com/sxs-collaboration/spec/wiki/Building-SpEC) to compile SpEC

If you ever need remake SpEC, on a compute node in your spec directory, do 

```make allclean -j12```

and then re-compile spec with 

```make parallel```









