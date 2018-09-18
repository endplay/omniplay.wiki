Omniplay is our implementation of Arnold, using version of the the linux kernel (3.5.0) with deterministic replay.  This page holds information on installing and using the omniplay system.  For information on omniplay development, please see [[Hacking Omniplay]].


= Installing Omniplay =

This info is also available (hopefully up-to-date) in the README.

== One Time Setup ==

=== Setup your OMNIPLAY_ENVIRONMENT ===
Run the following code one time to setup your $OMNIPLAY_DIR environment

Assuming that <omniplay> is the root directory where you checked out the source:

    cd <omniplay>/scripts
    ./setup.sh
    source $HOME/.omniplay_setup

NOTE: You may also check out ./setup.sh -h and see if you want any of the additional options.  setup.sh may be run again at any time, the changes will be seen upon logging out and logging back in.


=== Prepare your kernel for building ===
Also, setup an inital .config image for your kernel.  If you don't want to muck around with building one yourself one is available here:

    cd $OMNIPLAY_DIR/linux-lts-quantal-3.5.0
    wget http://web.eecs.umich.edu/~ddevec/omniplay.config
    mv omniplay.config .config


=== Special run instructions ===
Some applications require special changes to run.  These changes should be configured once within your system.

==== Remove AppArmor ====
Some applications (like Evince) require AppArmor to be disabled.
Turn off and remove AppArmor

    sudo /etc/init.d/apparmor stop
    sudo /etc/init.d/apparmor teardown
    sudo update-rc.d -f apparmor remove

==== Increase VMALLOC size ====
Some application logs (like Firefox) require lots of kernel memory.

Add 
    vmalloc=256M

to GRUB_CMDLINE_LINUX_DEFAULT in /etc/default/grub

Some additional recommend changes you should make to /etc/default/grub:

Change the first three lines to the following: (You should have to add the second line- GRUB_SAVEDFAULT)
    GRUB_DEFAULT=saved
    GRUB_SAVEDEFAULT=true
    GRUB_HIDDEN_TIMEOUT=10

The changes above will set grub up to always choose the last OS you selected through the GUI available in vSphere. 

NOTE: After changing /etc/default/grub you should run:

    sudo update-grub

to apply the changes.

==== Make PulseAudio use shared memory ====
If pulse audio uses shared memory, your replay cache will grow way too fast.  Disabled shm in pulse audio.

In /etc/pulse/daemon.conf and /etc/pulse/client.conf, uncomment and modify the line
    ; enable-shm = yes

to

    enable-shm = no

This will cause pulseaudio communication to go through sockets.

== Building the kernel ==

If you're building the kernel on a fresh system, you'll need build dependencies:
    sudo apt-get build-dep linux-image-3.5.0-54-generic g++

To build (and run) the kernel, run the following

    cd $OMNIPLAY_DIR/linux-lts-quantal-3.5.0
    sudo ./compile
    # You'll only need to do a modules_install if your modules were rebuilt, usually this is not the case (with the exception of your first build), and you wont have to
    sudo make INSTALL_MOD_STRIP=1 modules_install
    # You'll also only need to do the 2nd compile if you had to do a make modules_install
    sudo ./compile
    sudo reboot

NOTE: The compile script will also build your "test" tools.

You could alternatively (and equivalently) run:

    cd $OMNIPLAY_DIR/linux-lts-quantal-3.5.0
    make
    sudo make modules_install
    sudo make install
    sudo make headers_install INSTALL_HDR_PATH=$OMNIPLAY_DIR/test/replay_headers
    sudo reboot

== Building Glibc ==
To build glibc, run the following:

Dependencies:

    sudo apt-get install gawk texinfo autoconf gettext

One-time configure:

    cd $OMNIPLAY_DIR/eglibc-2.15/
    mkdir build
    mkdir prefix
    cd build
    LD_LIBRARY_PATH="" ../configure -prefix=$OMNIPLAY_DIR/eglibc-2.15/prefix --disable-profile --enable-add-on --without-gd --without-selinux --without-cvs --enable-kernel=3.2.0
    sudo mkdir /var/db
    sudo chown $USER /var/db
    mkdir ../prefix/etc/
    touch ../prefix/etc/ld.so.conf

To build/install:

    cd $OMNIPLAY_DIR/eglibc-2.15/build
    # Feel free to use -j<# cores+1> for a parallel make...
    LD_LIBRARY_PATH="" make
    LD_LIBRARY_PATH="" make install

Also, run some misc fixups (once):

    LD_LIBRARY_PATH="" cd $OMNIPLAY_DIR/eglibc-2.15/prefix/lib
    LD_LIBRARY_PATH="" ln -s /usr/lib/locale

== Building the tools ==
To build the tools (no installation):

Note: Depends on the headers_install step from building the kernel

    cd $OMNIPLAY_DIR/test/dev
    make
    cd ..
    make

= Running the System =

== Pre-reqs ==
Before running the system there are some per-boot things you must do...

== Setting up devspec ==
There are three methods to insert our kernel module.  The first two (preferred) are:

Run the (smart-ish) module insertion script:

    $OMNIPLAY_DIR/scripts/insert_spec.sh

Have setup.sh automatically insert the module on login:

    # Note, you may rerun setup at any time to change your configuration (or to uninstall)
    (When setting up)
    cd $OMNIPLAY_DIR/scripts
    ./setup.sh --spec

Run the (dumb) module insertion script:

    cd $OMNIPLAY_DIR/test
    sudo ./setup.sh

== Working on Omniplay ==
Now you can record programs.  You will need to know your dynamic link path.  You can
look in /etc/ld.so.conf.d/ to figure this out.  A typical path might be:
/lib/i386-linux-gnu:/usr/lib/i386-linux-gnu:/usr/local/lib:/usr/lib:/lib

One you determine this, you can record a program by knowing its fully-qualified pathname

    ./launcher --pthread $OMNIPLAY_DIR/eglibc-2.15/prefix/lib:<libpath> <fq program> <args>

This will record the execution of that program, as well as any children spawned by that program.
So, an easy way to record programs is just to launch a shell that is replayed.  Anything started
from that shell will also  be replayed:

$ ./launcher --pthread $OMNIPLAY_DIR/eglibc-2.15/prefix/lib:<libpath> /bin/bash

You should now see that the following directories are being populated:

=== replay_logdb ===

/replay_logdb:

This contains the logs of non-determinism plus the initial
checkpoints.  Each directory is a separate replay group named with an
id that increments over time.  Within each directory you should see
klog* files (which are kernel-level nondeterminism), ulog* files
(which are user-level nondeterminism) and ckpt files (the initial
checkpoints).

A new replay group is created on each successful exec.  The replay
group contains all threads and processes spawned by the execed process
(up to the point where they do execs and start new replay groups)

=== replay_cache ===
/replay_cache:

This is a copy-on-read cache of file data.  Cache files are named by
device and inode number.  If a file changes over time, past versions
are additionally named by their respective modification times.

You can replay a given group with id <id> as follows:

$ ./resume /replay_logdir/rec_<id> -pthread <omniplay>/src/omniplay/eglibc-2.15/prefix/lib

Keep in mind that a recording process can not initiate a replay.  So,
do this from some shell other than the recording bash shell that you
started above.  Also, a recording must finish in order for you to
replay it successfully.

A successful replay will print the message "Goodbye, cruel lamp! This
replay is over" in the kernel log (use dmesg to check).  An
unsuccessful replay may or may not print this message.  It will also
print out error messages in any event.

If you would like a simpler way to replay all groups from id <m> to <n>, try:

    ./testall.py <m> <n>


(omitting the last <n> argument replays everything from m onward).   The replaying
will stop if any replay was unsuccessful.

= Debugging Tools =
5) Debugging and tools

Use parseklog to examine a kernel log.

    omniplay/test/parseklog /tmp/logs/klog.id.* > parsed_klog

Use the user-level debug log.
Turn on the USE_DEBUG_LOG macro in eglibc-2.15/nptl/pthread_log.h AND linux-lts-quantal-3.5.0/include/linux/replay.h

= How to build Packages =
Find the package for the executable you want to debug

    dpkg -S <fully-qualified pathname>

Get the source for that package

    sudo apt-get source <package>

Get build dependencies:

    sudo apt-get build-dep <package>

If you need to build with debug symbols, add the following to environment

    export DEB_BUILD_OPTIONS="debug nostrip noopt"

Build the package as is

    dpkg-buildpackage -us -uc -nc

Build the package with the changes you made

    debuild -us -uc -b

Install the packages you build

    sudo dpkg -i ../*foo*.deb

= Replaying with Pin =

Download Pin version 2.13 from:
[http://software.intel.com/en-us/articles/pintool-downloads here]
(This link is broken? Intel only offers Pin2.14 for download from their website now)

The Pin tools are in the folder, pin_tools.

To build:

    cd omniplay/pin_tools
    make PIN_ROOT=<pin_root>

where pin_root is the location where you untar'ed the Pin folder from the download above.


Ubuntu versions after 10.10 no longer allow processes to ptrace a random process unless you run as root. 
This breaks all of our Pin tools. To fix this, go into /etc/sysctl.d/10-ptrace.conf and change the line:

    kernel.yama.ptrace_scope = 1

to be:

    kernel.yama.ptrace_scope = 0


In order to replay with Pin, we need extra information about the
memory maps that the program will use. We can either save this
information on when a process is being recorded or replayed.

To record a process and save the mmaps:

    launcher -m <prog>

If you didn't record the mmaps are record time, replay a process and
save the mmaps:

    resume <dir> -m

It will save a file called "mlog" containing the list of mmaps
(test/parsemlog.c should parse the mlog).

Then, replay with pin:

    resume <dir> -p

The replay will pause and will resume when Pin is attached.

Attach Pin (the full path for the tool is needed):
 
    $HOME/pin-2.13/pin -pid <pid> -t $HOME/omniplay/pin_tools/obj-ia32/print_instructions.so

= Omniplay .config file =

To build the kernel you'll need a valid kernel .config file.

A default version may be found [http://web.eecs.umich.edu/~ddevec/omniplay.config here].  Save it in your omniplay repository at <omnipliay>/linux-lts-quantal-3.5.0/ as .config
then run make menuconfig from that directory.
