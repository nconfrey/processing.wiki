The Processing Development Environment (PDE) is currently tested on:

1.  Mac OS X 10.10 (and a little 10.9)
2.  Windows 7 (32-bit and 64-bit)
3.  Maybe Windows 8.1?
4.  Ubuntu Linux 12.04 (32-bit)
5.  Ubuntu Linux 14.04 (64-bit)

These are the operating systems that are on machines at the Processing
Release Testing And Quality Assurance Center (the PRTAQAC, which bears a
suspicious resemblance to Ben's apartment).

At the moment, OS X 10.10 gets the most testing because that's what's
used for development. If you run into trouble, you've gotta let us know,
the PRTAQAC is badly understaffed.

*Also check out the [Troubleshooting](Troubleshooting "wikilink") page
for platform-specific issues.*

Windows
=======

Windows is generally the the best platform for running Java
applications. It's not because we like Windows (we don't) but that's
just how it is.

We are not supporting or testing with Windows Vista. We went
straight from Windows XP to Windows 7.

Very little testing happens on Windows 8. When we do, we only use the latest version (8.1).

The 32-bit version of Processing is recommended on Windows.

It's not possible to use Processing with Windows 98, ME, or 2000. Recent
Server editions are not supported, though they should work.

Mac OS X
========

Java on Mac OS X has always dragged behind other platforms.

-   As of Processing 3.0, OS X 10.10 receives the most testing. If you're
    using an earlier version, you should consider upgrading because even
    Apple is aggressively dropping support for earlier versions.

-   Mac OS X 10.8.3 or later is required to run Processing 3. Mac OS X
    10.9+ is recommended. A 64-bit machine is also necessary.

-   Processing 2 was the last version to support OS X 10.7.

-   Starting with Processing 2.1, we are no longer using Apple's
    (deprecated) version of Java and have switched to the Oracle
    release. This means:
    -   Processing is only 64-bit on OS X, because Oracle's Java only
        supports 64-bit machines.
    -   There will be bumps in the transition. Help me fix them.
    -   The download size is larger, because an entire JRE has to be
        embedded.

- Apple has long since discontinued support for their version of Java that was used on older versions of Processing. In fact, it won't even be available in future versions of OS X. As such, it's especially important to move things from Processing 1.x and 2.x up to 3.0. More information, straight from [the horse's mouth](https://developer.apple.com/library/prerelease/mac/releasenotes/General/rn-osx-10.11/index.html):
  > OS X v10.11 is the last major release of OS X that will support the previously deprecated Java 6 runtime and tools provided by Apple. Applications or features that depend upon Java 6 may not function properly or will not launch when Java 6 is removed.

-   The key conventions in Processing are closer to other programmer's editors
    on OS X (TextWrangler, Eclipse, etc) than other OS X defaults. This makes some people
    unhappy. Those people can manually edit preferences.txt (its
    location is listed in the Preferences window) to change a line or
    two:

``` {.processing}
 # The home and end keys should only travel to the start/end of the current line.
 # The OS X HI Guidelines say that home/end are relative to the document.
 # if this is not to your liking, this is the preference to change:
 editor.keys.home_and_end_travel_far = false

 # The home and end keys move to the first/last non-whitespace character, 
 # and move to the actual start/end when pressed a second time. 
 # Note that this only works if editor.keys.home_and_end_travel_far is false.
 editor.keys.home_and_end_travel_smart = true
```

#### Retina Support

For 3.0 alpha 10 and later, use the `pixelDensity()` command to enable 
super-crisp rendering on retina displays. [See here](http://beta.processing.org/reference/pixelDensity_.html) for the reference.

Linux
=====

With any luck, the Linux release should work fine by simply changing to
the processing folder and typing

` ./processing`

On Linux, the Processing application is just a shell script. If you set
up a launcher (e.g. in Ubuntu), be sure to set the working directory to
the folder that contains the shell script. It's not smart enough to find
its own path. (If you can write a version that's smarter, please let us
know).

Most problems on Linux come from the version of Java that's included in
the download being incompatible with the OS. In that case, remove (or
rename) the included ‘java’ folder, and replace it with a usable version
of the JRE 7. You can also symlink it to a JRE that's installed on your
machine. Be sure that the symlink is set up relative to the ‘processing’
shell script such that ./java/bin/java points to the ‘java’ binary. Take
a look at the folder structure of the included ‘java’ folder to see how
it works.

If you replace the 'java' folder, you'll lose the default fonts used for
the PDE. You can get them back by copying the “SourceCode” items from
the included java/lib/fonts folder to your new java/lib/fonts.

Due to incompatibilities, **OpenJDK is not supported.** You'll need a
regular Java release downloaded from Sun/Oracle. The GNU Classpath, GCJ,
GIJ combination will not work with Processing. OpenJDK and IcedTea also
have problems, particularly with running sketches full screen or with
multiple displays or even window sizing. Bottom line: use the version
from Oracle.

If you get Processing to run properly, the Sketch → Show Sketch Folder
command may not be available. Processing will attempt to find kde-open
and gnome-open, and if neither is available, the menu item will be
dimmed. To fix this, you must set a launcher for your platform. Add a
line to \~/.processing/preferences.txt that specifies its location:

`launcher.linux = /path/to/launcher_app`

Other Platforms
===============

Because Processing is written in Java, it should run on any platform
that supports Java 1.6. If you'd like to get it running on BSD, Irix,
AmigaOS, BeOS... whatever, do the following:

1.  Download the Linux version, and replace the “java” folder with
    versions that support your platform. (See the Linux instructions
    about linking to a proper JDK).
2.  Next, mess with the shell script if necessary to get things up and
    running.
3.  If you have success, share the details for others.

#### ARM Linux

Processing is designed (and supported) to run on Oracle Java. While
people have had various degrees of success with running it on ARM based
devices like the Raspberry Pi(ARM 11) using open-jdk, etc, 
we have no plans to support it. Using an alternative to Oracle Java
will break Processing.

#### OpenBSD

Users of OpenBSD can use the ports and packages framework to install
Processing using the following command:

`pkg_add processing`

Please note this package is not created by the Processing team and any
possible issues should initially be reported to the package maintainer.

Java Versions
=============

Across all platforms, Processing uses an embedded version of Java 7, so
no additional installation is necessary.

Note that the preprocessor does not support Java 7 language/syntax
features, and there are no plans to implement them. [Care to
contribute?](http://github.com/processing/processing)

Users should never have to install Java, because it's embedded with
Processing itself. Reinstalling Java will generally be a useless
exercise, unless you've messed with the files and folders in the
Processing download.

### Java 8

Processing 3 uses Java 8. 
Starting April 2015, Oracle will no longer be fixing bugs in Java 7, so we had to make the switch.

We [don't yet support](https://github.com/processing/processing/issues/3054) 
any of the Java 7 and Java 8 language features. Please help us fix this.
Advanced users can always make use of Java 8 features from another IDE.
If you're such a person and you find a problem, please help us by
[submitting a fix](http://github.com/processing/processing).

### Java 9 

Ha! No.