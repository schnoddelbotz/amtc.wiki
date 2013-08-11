*work-in-progress / draft / kind-of-a-roadmap / amtc-config does not exist yet*

Intro: AMT remote power management using amtc [DRAFT]
-----------------------------------------------------

The development intension behind amtc was to be able to
efficiently monitor, power-control on a scheduled basis
and interactively manage a bigger bunch of PCs equipped
with Intel vPro technology, distributed over several rooms.
Having a practical tool for this purpose massively eases
system management procedures, from scheduled, unattended
OS-re-installs to individual, interactive remote power
management needs.

This document shortly outlines the steps required to
get your own AMT&`amtc` setup up and running.

before you start with amtc
--------------------------
To be a `amtc` user candidate, you must have at least one
PC that is equipped with Intel vPro/AMT technology. For
enterprise purposes, automated client configuration (called
'provisioning') using a deicated vPro provisioning server can
be useful. For home use and getting started with amtc to control
some local hosts, the simple AMT mode (not requiring TLS, formerly
called 'Small Business mode') might well be sufficient.
As soon as AMT is enabled on a client, it should be reachable
using your web browser on TCP port 16992 (or 16993 for TLS).
From this point on, the host can be managed using `amtc`.
To ensure it can be woken up even if powered off, ensure
to disable any 0-watt power features in your system's BIOS.
There are lots of demos on how to manually provision AMT, in brief it's just...

* Press Ctrl-P upon powerup
* login to Intel ME BIOS, using default password `admin`
* type new, complex password twice
* set AMT feature to enabled state
* configure AMT; just switch off what you don't need (SOL, KVM, IDE-R?)
* finish configuration by selecting 'Activate network access'
* exit ME BIOS

This will make AMT available on the same IP as the one
your booted OS receives via DHCP.

amtc - effectively managing AMT hosts using the shell / CLI
-----------------------------------------------------------
`amtc` comes out of lab environments, where systems need to
be automatically powered on in the morning (see below for
scheduling examples) and rebooted multiple times a day
into different, partially diskless, operating systems.
For people used to using a command line for getting their
work done, `amtc`'s command line interface will be
a welcome companion.
Before using amtc, you have to

* create the list of groups/rooms to be managed, including their hosts
* provide the password (we assume a distinct one per room here)

The utility `amtc-config` will assist in creation and
maintenance of these values. Feel free to combine `amtc-config` with
your favourite data source (let it be AD/LDAP or any other kind of database).
The following example outlines initial configuration to
final amtc usage. Enjoy!

```bash
# Start by creating a initial amtc configuration file
amtc-config -init

# A file named `.amtc` will be created in your user account's home
# directory. Its permissions will be set to 400 (read+write
# allowed for the owner only). NOTE that it will contain the
# plaintext AMT password required to communicate with your
# hosts.

# Only relevant for multi-instance amtc setups on a single host:
# You may pass the option `-f [FILENAME]` to specify a different
# configuration file than the default `~/.amtc`. But the preferred
# way of separating different AMT user groups is to assign
# them individual accounts on the machine running amtc.

# Start by creating a room, named "O 815" here.
# A room ID will be created, by removing non-letters or numbers from the name.
amtc-config -create -room "O 815"

# You may verify success by running
amtc-config -rooms

# Add two hosts to your rooms, using their resolvable hostnames
amtc-config -create -host "testbox-001.local" -room "O 815"
amtc-config -create -host "testbox-002.local" -room "O 815"

# Two mass-add 20 hosts that are sequentially named using
# leading zeros, try something like
for h in $(seq -f 'testbox%03g' 10 30); do
 amtc-config -create -host "$h.local" -room "O 815"
done

# We should now have 22 boxes in "O 815" -- let's verify:
amtc-config -room "O 815"

# Set the AMT password to use for hosts in room "O 815"
amtc-config -password -set -room "O 815"
# It will ask for the plaintext password.
```

You are now ready to manage your hosts! Go for it...
```bash
# A session usually starts by exporting the AMT_PASSWORD for the room:
AMT_PASSWORD=`amtc-config -password -get -room "O 815"`
export AMT_PASSWORD

# Let's get the power state of our hosts in room "O 815"
amtc `amtc-config --room "O 815"`

# Let's turn on our first test host
amtc -u testbox-001.local

# Now, let's turn on all hosts
amtc -u `amtc-config --room "O 815"`

```
Yes, `amtc-config` is no requirement to use `amtc`.
Living without `amtc-config` can be done like this:
* create a shell fragment defining your rooms:
```bash
room1="testhost1 testhost2 testhost3"
room2="jimspc joespc jackspc"
export room1 room2
```
  For example, put this into a file named ~/.myrooms.env and source it upon login.
* create a shell fragment named ~/.amtpasswd-room1, let it export AMT_PASSWORD.
  manually source the file before running `amtc`.
* this allows running `amtc` like...
```bash
# do this only if it does not happen inside your .bashrc
. ~/.myrooms.env

# this will export AMT_PASSWORD
. ~/.amtpasswd-room1
# note: yes, there will be a -passwordfile option for amtc...

# now, look at the room and power it up:
amtc $room1
amtc -u $room1
```



scheduled AMT remote power management
-------------------------------------
As soon as your CLI setup works, you can use amtc to monitor
and control (power-up or -down...) on a scheduled basis.
`amtc` has a `-q` command line switch, which makes it behave
like any good unix toy: no news is good news. In combination
with `cron` this makes a flexible and robust solution for
your scheduled remote power management needs.
Look at this example amtc crontab entry:
```bash
15 7 * * mon-fri amtc -uqw 5 `amtc-config --room 'A 47.11'`
```
This line will do this for you:
* At 7.15am, on every day of the month and in every month from monday-friday,
* run amtc to powerup (-u) the room A 47.11
* let amtq be (-q)uiet, which means that you will receive
  a mail if (and only if) at least one host could not be
  powered up successfully.
* let amtc (-w)ait 5 seconds after turning on each PC

NOTE: As of v0.2.4, `-q` is not available yet.

amtc-web - AMT power monitor and control web-GUI using amtc
-----------------------------------------------------------
At least for getting an quick overview over multiple rooms,
a GUI may be the smoother choice than the CLI. `amtc-web` started with
just this in mind, and it does this already - very well :-).
But live-control and state logging are integrated, as soon as
i finished OS detection in `amtc` (i.e. tcp port probing).
To get started with amtc-web, put the named folder somewhere
below your webserver's DocumentRoot. Currently, you'll still
need to be a bit creative to create CGI scripts that call
amtc to gather roominfo yourself... See, work in progress ;-)

![amtc-web as of 0.2.4](https://raw.github.com/schnoddelbotz/amtc/master/amtc-web/img/amtc-web-0.2.4.png)