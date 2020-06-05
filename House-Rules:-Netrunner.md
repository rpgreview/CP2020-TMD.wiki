* [1337 h4xx0rz need skillz](#1337-h4xx0rz-need-skillz)
* [Multi-Tasking](#multi-tasking)
* [Information Wants To Be Free](#information-wants-to-be-free)
  * [There's no such thing as a free lunch](#there's-no-such-thing-as-a-free-lunch)
  * [Okay, some things are free, so long as your time isn't worth anything ...](#okay-some-things-are-free-so-long-as-your-time-isn't-worth-anything-...)
  * [Multi-booting](#multi-booting)
  * [Virtualisation](#virtualisation)
  * [Compatability Layers](#compatability-layers)
  * [Piracy, Reverse Engineering, Porting, and Optimising](#piracy,-reverse-engineering,-porting,-and-optimising)
* [Language Choice](#language-choice)
  * [Scripting](#scripting)
  * [Compiled Languages](#compiled-languages)
* [New Programs](#new-programs)
  * [Intrusion (INT + Interfacing)](#intrusion-int-+-interfacing)
  * [Decryption (INT + Mathematics)](#decryption-int-+-mathematics)
  * [Detection/Alarm (INT + Awareness/Notice)](#detection/alarm-int--awareness/notice)
  * [Evasion/Stealth (INT + Interfacing)](#evasion/stealth-int--interfacing)
  * [Protection (TECH + Systems Administration)](#protection-tech--systems-administration)
  * [Utilities (TECH + Systems Administration)](#utilities-tech--systems-administration)

## 1337 h4xx0rz need skillz

We will turn most Netrunner tasks into skill rolls modified by program Strength.
Most operating systems come with basic software which can perform many tasks without needing specialised additional programs.

That is, you can assume you always have access to all the following programs:

* Security Administrator's Virtual Accomplice for Network Testing (SAVANT)
* Cracker John
* Bullpup
* Canny
* Cloak of Elvenkind
* Dodger
* AutoclAV
* Cryptkeeper
* SysUtils

Skills correspond to program Classes/Functions like so:

* Awareness/Notice: Detection/Alarm
* Interfacing: Intrusion, Evasion, Stealth, Anti-Personnel
* Mathematics: Decryption
* Programming: Controllers
* Systems Administration: Protection, Anti System, Anti-IC, Utilities (except NetMap)
* Library Search: NetMap

Bypassing an LDL requires beating `5 + 5 x Security`.
Eg, the Mexico City LDL has Difficulty 10, while Beijing is more imposing at 20.

For every five points by which you exceed the LDL Difficulty, you increase the Trace Value of that LDL for the duration of the run.


## Multi-Tasking

We admit a variant of the Multi-Tasking rules from p144, RBGttN.

Although parallelisation in CP2020 TMD is lagging behind our own timeline, it is available on some combinations of operating system and hardware.
The baseline Multi-Tasker program requires MU6, Strength 5, and costs 1250eb.
It permits an extra action per Net Turn, at a penalty of -1 Speed per action, up to a maximum of half the Multi-Tasker Strength (round up).

For variants with different Strength, assume cost of 1 + Strength MU and 250eb x Strength.


## Information Wants To Be Free

### There's no such thing as a free lunch

Since desktop computing did not gain as much traction in the TMD timeline as our own, Linux never really took off.
Then again, neither did Windows or Macs.
There is, instead, a sharper division between enterprise Unix (TM) variants, used in data centres, and embedded operating systems used in firmware (including cyberware and many portable devices).

The proprietary Unixes cost 1,000eb for a licence with minimal support;
by paying many thousands of dollars more per annum, you can also bundle in support and access to a wide variety of non-standard enterprise software.

The embedded operating systems are quite diverse.
Some are proprietary and come in families related by manufacturer;
the manufacturers are usually cagey about releasing such source code, and it may be hard to customise or find typical software for these operating systems.

However, never fear, many small devices (including all typical cyberdecks) simply use variants of the [Mach](https://www.cs.cmu.edu/afs/cs/project/mach/public/www/mach.html) operating system.
This means the software is essentially interchangeable, with a wide variety of programs available, including Multi-Tasker and anti-personnel programs;
the only downside is none of it is free.

So, while most hackers in our own timeline can easily build a complete, secure, and customisable system based completely on free and open source software (FOSS), this is less straightforward in Cyberpunk 2020.


### Okay, some things are free, so long as your time isn't worth anything ...

However, all is not lost for the Stallmans of Cyberpunk.
There are a few general purpose operating systems which can be acquired either free or cheap, which can be installed on many devices (including cyberdecks), and which can run free clones of many popular programs.

In general, the free operating systems are not known for supporting exotic software.
This means anti-personnel software and software from supplements is unavailable at the start of the game.
Thus, most free operating systems do not have the Multi-Tasker program available.
You might have the opportunity to program or find non-standard software after the game starts.

Each OS has certain specialisations:

* [Plan 9 From Bell Labs (9P)](https://9p.io/plan9/): All Evasion/Stealth and Control software is at either +1 Strength or half MU. +1 Movement per Turn. All Systems Administration tasks are at +5 Difficulty.
* [Mach](https://www.cs.cmu.edu/afs/cs/project/mach/public/www/mach.html): The Multi-Tasker program is freely available and only costs Strength MU (not 1 + Strength). -1 Speed.
* [MINIX](https://www.minix3.org/): All Protection and Control software is at either +1 Strength or half MU, and +1 firewall Strength. -1 Speed and -1 Movement per Turn. All Systems Administration Tasks are at +5 Difficulty.
* [Various BSDs](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution): Utilities and Demons are at +1 Strength or half MU.

Note that software created for one operating system will not work on the others.
Eg you can't obtain a 9P Invisibility program with Strength 4 and expect it to work on MINIX.

Installing an operating system involves various stages:

1. Partition and format storage.
2. Install bootloader.
3. Install the kernel and arbitrary utilities.
4. Configuration.

Each step requires an easy (Difficulty 10) Systems Administration rolls.
Each roll requires an hour.
Repeats are permitted on failure.
However, you do risk bricking the device on a critical failure.

### Multi-booting

Multi-boot is possible, at a penalty of 1MU and +5 Difficulty per extra OS for the partitioning and bootloader steps.
This decision cannot be deferred.
If you later change your mind about the maximum number of operating systems you want to install, you'll need to wipe the entire system and start from scratch.

It is possible to multi-boot free OSes alongside either the hardware's original OS and/or with proprietary Unixes.

You don't need to install all the OSes straight away.
Once you have the partitions ready and the bootloader configured to permit multiboot, the kernel/utilities installation and configuration rolls may be deferred.
These steps are at the usual Difficulty 10 and take an hour each, and need to be repeated for every OS.

Switching between operating systems in a multiboot system requires a hard power cycle, in meatspace time.
Allow one Round for the poweroff, another Round for powering on and selecting the operating system, and another Turn to complete booting the chosen OS.

### Virtualisation

Proprietary Unixes, Mach and its derivatives, MINIX, and the BSDs are able to act as _hypervisors_, emulating the underlying hardware to run another operating system without needing to boot into it.
This obviates the need for bootloader configuration, and it is not necessary to set aside aside partitions.

The price:

* You must run the Hermes virtualisation suite; like Multi-Tasker, it requires 1 + Strength MU and permits a maximum number of VMs equal to half its Strength.
* One MU is still needed per OS image (along with the extra software required for each separate OS)
* The kernel/utilities installation and config steps are still needed when setting a VM up for the first time, with +5 Difficulty each.
* Booting a virtual machine still takes a Turn.
* Virtual machines are at -1 Speed.
* Virtual machines consume one CPU.

It is possible to overcommit CPUs, with a cumulative -1 Speed per process.
Eg if your deck only has one CPU, you can still run a virtual machine on it, but your deck's base speed will be at -1 and the VM will be at -2.
Running two virtual machines on a single-CPU deck will impose -2 Speed to the deck overall, with each VM at -3 Speed.

Whereas, if your deck has two CPUs, you could run a single VM on the extra CPU, with no penalty to the deck, and the VM at -1 Speed;
or two VMs on the extra CPU, each at -2 Speed.

Virtualisation can mitigate the effects of malware.
If you run a corrupted program which attempts to run Intrusion or Anti System programs against your deck, it will instead only affect the virtual machine, unless it is exotic software specifically programmed to break virtualisation.

### Compatability Layers

Rather than full virtualisation, some operating systems have software which can provide an interpretation layer for software from other operating systems.
Whether the host operating system has such software available is case-by-case for each source operating system.
When the software is available, it takes MU equal to its Strength.

The interpretation is often imperfect.
Many programs will fail completely or be at a penalty to Strength.

Roll `TECH + Systems Administration + Interpreter Strength + 1d10` against a difficulty of `20 + Interpreted Program MU + 1d10`.
A simple success means the program runs at -1 Strength.
Beating the Difficulty by 10 or more runs the program at +1 Strength.
These results persist for a month before a re-roll is required.

Failed rolls can be re-rolled, but they require a cumulative extra hour per attempt to research workarounds.
Eg, after the first failure, you need to spend an hour on Library Search to look for a workaround;
if the second roll is also a failure, you will need to spend two hours on Library Search before being able to make your third attempt.

Critical failures don't cause damage, but they do require a reboot, in addition to the time looking for a workaround.

### Piracy, Reverse Engineering, Porting, and Optimising

If you have the source code for a program written for one operating system, you can patch it to run on another OS at half the usual difficulty to write the program from scratch.
You can assume that the source for most programs on all free operating systems is open, making it easy to port such software to other OSes.

Eg, if you have a copy of Backup for Mach, its original programming difficulty would have been 14 (Utility = 10, +4 for Strength).
Thus, porting Backup to Minix would only require beating a difficulty of 7.

If you don't have the original source code, but you do have a copy of the program, you can use a Decompile program (below) to reverse-engineer it.
If you do want to reverse engineer a work, it can't be copy protected.
Most proprietary software is copy-protected, but can be patched to override copy-protection with a Programming roll against Difficulty 20.
As stated on p141, more exotic software (anti-IC and anti-personnel) has a higher difficulty, and harsher penalties for failing the roll.

Thus, if you wanted to compile a copy of Hellhound for BSD, you would need to follow these steps:

1. Buy a legitimate Hellhound binary for proprietary Unix, at 10,000eb.
2. Remove the copy protection, as per p141.
3. Reverse engineer it by using the Decompile program (below).
4. Roll Programming vs Difficulty `5 + 40/2 = 25` to add BSD support.
5. Use the Compile program (below) to generate the actual program from the modified source.

Adding copy protection to a work adds a +5 to the difficulty of writing the program, to obtain a basic Difficulty 20 to break the protection.
Additional difficulty to breaking the protection can be be imposed at a one-for-one increase in programming difficulty.

Finding software which has already been copy-broken requires a Library Search against difficulty equal to half the original programming difficulty.
Add +10 to the difficulty if you also want a copy of the source code without having to reverse engineer it yourself.
Finding the software with Library Search is not illegal, but downloading it often is, and will be monitored, especially if the software is expensive or dangerous.
Succeeding at the Library Search will not prevent this monitoring.

Even once you find and download the software, there are no guarantees it is safe.
When you pay 10,000eb for a legitimate copy of Hellhound, you can usually trust that the program won't turn on you;
when you succeed at your Difficulty 20 library search to find a "free" copy of Hellhound, all bets are off.

In general, the first time you go to use pirate software, roll 1d10 and check the following outcomes:

* 1: It is actually anti-personnel and anti-system software which immediately turns on the Netrunner and their deck.
* 2: It is anti-system software which will aim to damage the deck or corrupt data on the filesystem.
* 3-4: It appears to work normally, but contains an intrusion program such as a worm which will provide a backdoor to the system for third parties.
* 5-6: It's not malicious, but it's flawed, operating at only half Strength.
* 7-8: It's at -1 Strength.
* 9: It works normally.
* 10: It actually works better because copy protection was inhibiting key functionality. +1 Strength.

As stated [above](#virtualisation), you can try running the program in a virtual machine to test for negative effects.
The idea might cross your mind to try reverse engineering and inspecting the source for adversarial code, but in practice this is almost impossible to do properly ([1]).
For the effort involved, you might as well just write it from scratch.

[1]: https://security.stackexchange.com/a/192557

Given the source of an existing program, you can also improve it in a number of ways.
After writing the program in the usual way, you can do the Programming roll _again_ with assistance from the Profile program (below).
A successful roll implies you were able to tune the program for either better functionality or smaller space.

Furthermore, any improvements to the source code stack with possible Compiler optimisations (see below), although you can never decrease MU below 1.


## Language Choice

This section will be relevant if you plan to write your own programs from scratch.

When writing a program from scratch, you have a choice about what language to write it in.
Some languages are intended to be "closer to the machine", permitting smaller and faster binaries, but placing a greater burden on the skills of the programmer;
in the opposite direction, scripting languages permit fast and easy development, but are weighed down by the need for interpreters which are slower and require more room.

Furthermore, once you write a program in one language, it isn't often easy to translate it into another languages.
So, choosing the right language for the intended task is an important step when designing a new program.

There are two key types of language which have an effect in these simplified mechanics: compiled vs scripted/interpreted.
Compiled languages tend to result in smaller and faster programs.
The default core rules assume that all programs are compiled.

Scripting languages, which require an interpreter to be installed, are more commonly used in the real world, although they are not really considered in the CP2020 core rules.

When writing a new program, you need to make two decisions:

* Do you plan to compile it, or are you writing a script to be interpreted?
* Do you want to make any tradeoffs between Difficulty, portability, and possible optimisations?

### Scripting

Every operating system commonly used in CP2020 TMD comes with a shell program, an easy-to-use interpreter bundled with the OS itself (therefore no MU required).
Some shells are shared between operating systems; it's also possible to install additional shells in addition to the default (but extra shells do cost 1 MU each).
Even for different shells, they usually give a nod to [POSIX](https://en.wikipedia.org/wiki/POSIX), so it is often possible to write fairly portable scripts.

Writing a shell script is at -5 Difficulty and only takes one hour per point of Difficulty to write.
Add an additional hour to ensure it is POSIX compliant, allowing it to be easily run on other operating systems.

The downside is that shell scripts are capped at Strength 2.
They are good for automating common tasks such as "compress my files then back them up offsite every day at 3am", or performing basic filtering, sorting and cleaning of data, but they don't have much inherent functionality aside from being able to delegate tasks to more sophisticated programs.
If you were silly enough to write a combat program in shell script, you can assume it would impose -2 Speed.

More sophisticated scripting languages such as Perl, Tcl, and Lisp are never (or rarely) used as a system's shell, but they do facilitate the creation of powerful programs than shell scripts.
These languages do require the installation of an interpreter which takes 1 MU per language.
Programming difficulty is at -2, takes three hours per point of Difficulty, and program Strength is capped at 7.
When used for combat, such programs impose a -1 Speed penalty.

Regardless of whether it is shell script or something more sophisticated, interpreted programs are slower to use.
To execute them, you need to use RUN PROGRAM from the Menu once to invoke the interpreter and then once more to have it do the actual interpretation.

### Compiled Languages

If you want to create a compiled program, we'll essentially use the core rules, with some minor tweaks for Netrunners who want to do things in a non-standard way.

There are a lot of inefficiencies in the way humans conceptualise and communicate information; it is effectively impossible for humans to communicate to computers "natively".
Even when we write programs which get compiled into executable binaries, this comes with a lot of inefficiency, compared to what computers are truly capable of.
In a way, we are holding them back.

However, with effort, humans can choose to spend time on crafting code that is more similar to the machines' native tongue of electronic up-and-down signals.
It might not be perfect, but it can be more optimal and focused more carefully on getting the most out of your particular hardware.

Firstly, you can choose to write a program in _assembly_.
This is about as close as humans can reasonably get to true machine code.
Writing a program in assembly is at +10 Difficulty and takes four times as long.
They are also at +5 Difficulty for porting to other systems.

The benefit of writing a program in assembly is it takes half the usual MU (round up), and they offer either +1 Speed bonus when used in combat, or you can launch two assembly programs within the same Net Turn without penalty.

Conversely, languages can follow a bytecode model (such as Java in our timeline), which are almost like interpreted languages, despite requiring a compilation step.
Writing a program in one of these languages is at -5 Difficulty, only requires four hours per point of difficulty, and they are at -10 Difficulty for porting to other systems.
Every system does require its own "runtime" for interpreting the bytecode;
just like an interpreter, runtimes take 1 MU, and impose an additional step when trying to load the program from the Menu.

Every compiled language requires its own compiler taking 1 MU; if you also want to Profile your code, this too requires a separate profiler per language.


## New Programs

### Intrusion (INT + Interfacing)

**SAVANT**:
Strength 0, MU 0.
The Security Administrator's Virtual Accomplice for Network Testing (SAVANT) is a basic intrusion program which can perform a variety of scans, and checks a remote system against a database of common exploits.
Choose the amount of damage it can inflict; each 1D6 adds +5 to defending programs Awareness/Notice checks.
_ICON_: A burglar wearing a balaclava, equipped with various B&E and lockpicking tools.


### Decryption (INT + Mathematics)

**Cracker John**:
Strength 0, MU 0.
A naïve brute force program that can be used against code gates and file locks.
Since it does not come with a large database of known compromised accounts and passphrase hashes, it is more lightweight and less effective than the similar Wizard's Book.
_ICON_: A boy in a sailor outfit carrying a large nutcracker.


### Detection/Alarm (INT + Awareness/Notice)

**Bullpup**:
Strength 0, MU 0.
The SOHO version of the enterprise Watchdog series, bullpup is usually configured to sit at one spot in a subgrid and raise an alert if they detect unauthorised access.
They do not actively patrol, but can move at two squares per round to keep an eye on a known intruder.
_ICON_: A British bulldog, appearing to be asleep by default.

**Canny**:
Strength 0, MU 0.
Named for John Canny's work on edge detection, this program helps de-noise stealth attempts.
As it uses computationally simple signal processing instead of a machine learning agent, it is smaller and less powerful than SeeYa.
Successful use will not reveal all details, but instead will highlight edges.
When encountering obfuscation programs such as Cloak of Elvenkind, it can give a warning that things are not as they seem, but not what the true (hidden) icon is.
_ICON_: A visor or sunglasses which the Netrunner passively wears.

### Evasion/Stealth (INT + Interfacing)

**Cloak of Elvenkind**:
Strength 0, MU 0.
Adjusts the icons of whatever it is put over to make them seem like they belong.
As it only passively mediates iconography that the Netrunner has direct control over, rather than actively broadcasting noise, this program is smaller and less effective than Invisibility.
_ICON_: A traveller's cloak with shifting greyish-brownish-greenish camouflage.

### Protection (TECH + Systems Administration)

**Dodger**:
Strength 0, MU 0.
A suite of scripts for performing rapid and random reconfiguration of a Netrunner's system, making it harder for an attacking program to deploy a valid exploit.
_ICON_: When a Netrunner uses Dodger, they will appear to flicker and distort at random.

### Utilities (TECH + Systems Administration)

**AutoclAV**:
Strength 0, MU 0.
A basic antivirus program effective against Virizz and Viral 15.

**Cryptkeeper**:
Strength 0, MU 0.
An ubiquitous tool for encryption of files and filesystems.
Performs similar functions to Padlock and Filelocker.

**SysUtils**:
Strength 0, MU 0.
A suite of general-purpose systems administration software as might be installed on a minimalistic Unix system.
Covers similar functionality to Alias, Re-Rezz, File Packer and Backup.

**Compile (100eb)**:
Strength 4, MU 1.
Given source code (eg via _Writing The Program_, p168), outputs the actual program.
Using this program requires `TECH + Systems Administration + Compile Strength + 1d10` vs the original Difficulty/2.
Eg, compiling Hellhound requires passing a Difficulty 20 sysadmin roll, modified by compiler strength.
If you beat the Difficulty by 5 or more, you were able to choose an effective Compiler optimisation to either add +1 to Strength or -1 to MU (minimum of 1).
After you've successfully compiled a program once on a machine, subsequent re-compiles on the same machine are at -5 Difficulty.
Compiling a program takes one round per MU of source code.

**Decompile (150eb)**:
Strength: 5, MU: 1.
Given a copy of a program, generates plain text source code which could be later given to Compile.
Using this program requires `INT + Programming + Decompile Strength + 1d10` vs `15 + (Original Difficulty)/2`.
This does mean it will often be easier to re-implement a program from scratch, rather than reverse engineering someone else's work.
Furthermore, reading reverse engineered code is more difficult;
add +5 Difficulty for modification attempts.
However, it is a lot faster: decompiling takes one Turn per MU of the binary, compared to possibly hundreds of hours to write something from scratch.

NB: source code is 2x larger than the compiled binary program.
When compiling and decompiling, you need to make sure you have enough room for both the source and the binary.

**Profile 150eb**:
Strength 5, MU 1.
Given source code _and_ a compiled binary, ranks various paths through the source code to identify "hot spots" or unused cruft.
This permits adjustments to the source code which can result in either +1 Strength or -1 MU (to a minimum of 1).
Profiling can be reattempted for multiple improvements, but each attempt is at +5 (this includes failed attempts).
Note that each improvement adds +5 Difficulty to porting to other operating systems.
