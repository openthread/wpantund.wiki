This tutorial will walk you through the steps of using `wpantund` to give
your Linux or OS X based host an IPv6 interface on the simulated OpenThread
network.

This tutorial is a work in progress.

## Prerequisites ##

In order to follow this tutorial, you will need:

*   A host machine running OS X or some flavor of Linux.
*   `root` access on the above host machine.
*   `wpantund` installed on that host machine (Read [`INSTALL.md`][1] for
    detailed instructions)

## Preparation ##

Once you have all of the prerequisites, go ahead and check out a fresh copy
of OpenThread from <https://github.com/openthread/openthread>. (This
tutorial is based on commit [`a403e414`][2])

    $ git clone https://github.com/openthread/openthread.git
    Cloning into 'openthread'...
    remote: Counting objects: 6928, done.
    remote: Compressing objects: 100% (12/12), done.
    remote: Total 6928 (delta 1), reused 0 (delta 0), pack-reused 6916
    Receiving objects: 100% (6928/6928), 87.96 MiB | 13.08 MiB/s, done.
    Resolving deltas: 100% (2374/2374), done.
    Checking connectivity... done.

    $ cd openthread
    $

Go ahead and bootstrap and configure:

    $ ./bootstrap
    $ ./configure --enable-ncp --enable-cli --disable-docs --disable-tests --with-examples=posix
    checking build system type... x86_64-apple-darwin15.5.0
    checking host system type... x86_64-apple-darwin15.5.0
    checking target system type... x86_64-apple-darwin15.5.0
    checking filtered build system type... x86_64-apple-darwin
    checking filtered host system type... x86_64-apple-darwin

     ... snip ...

    configure:

      Configuration Summary
      ---------------------
      Package                                   : OPENTHREAD
      Version                                   : g0a65eca
      Interface                                 : 0.0.5
      Build system                              : x86_64-apple-darwin15.5.0
      Host system                               : x86_64-apple-darwin15.5.0
      Target system                             : x86_64-apple-darwin15.5.0
      Target architecture                       : x86_64
      Target OS                                 : darwin15.5.0
      Cross compiling                           : no
      Build tests                               : no
      Build tools                               : yes
      Minimum set of tests                      : no
      Prefix                                    : /usr/local
      Documentation support                     : yes
      C Preprocessor                            : gcc -E
      C Compiler                                : gcc
      C++ Preprocessor                          : g++ -E
      C++ Compiler                              : g++
      Archiver                                  : ar
      Archive Indexer                           : ranlib
      Symbol Stripper                           : strip
      Object Copier                             : 
      C Preprocessor flags                      :  
      C Compile flags                           : -g -O2 -Wall
      C++ Compile flags                         : -g -O2 -Wall
      Link flags                                :  
      Link libraries                            : 
      OpenThread CLI support                    : yes
      OpenThread NCP support                    : yes
      OpenThread examples                       : posix

    $

And now we build OpenThread:

    $ make
      CHECK    .local-version
      GEN      .local-version
    /Applications/Xcode.app/Contents/Developer/usr/bin/make --no-print-directory all-recursive
    Making all in include
    /Applications/Xcode.app/Contents/Developer/usr/bin/make  all-recursive
    Making all in cli
    make[4]: Nothing to be done for `all'.
    Making all in crypto
    make[4]: Nothing to be done for `all'.
    Making all in ncp
    make[4]: Nothing to be done for `all'.
    Making all in platform
    make[4]: Nothing to be done for `all'.
    Making all in src

     ... snip ...

    finished...
    make[2]: Nothing to be done for `all-am'.

    $

## Simulation ##

For the this tutorial, we are going to simulate one `cli` instance
(simulating some sort of embedded SoC device) and one `ncp` instance.
`wpantund` will be giving the host an IPv6 interface based on the `ncp`
instance.

First, open up three terminal windows. The first window will be for the
`cli` instance, the second for `wpantund`, and the third for messing around
with `wpanctl` and `ping6`.

### Starting the `cli` app ###

In the first window, from the openthread source directory, go ahead and
start the `cli` instance:

    $ examples/apps/cli/ot-cli 1

    >

You may not see the `>` prompt at first. If so, just press enter a few
times and you should see the prompt.

Type `help` and press enter, so that we can see the commands we have at our
disposal:

    > help
    help
    channel
    childtimeout
    contextreusedelay
    extaddr
    extpanid
    ipaddr
    keysequence
    leaderweight
    masterkey
    mode
    netdataregister
    networkidtimeout
    networkname
    panid
    ping
    prefix
    releaserouterid
    rloc16
    route
    routerupgradethreshold
    scan
    start
    state
    stop
    whitelist

    >

Let's go ahead and set up a new network with the following credentials:

* Network Name: `wpantund-test`
* X-PAN-ID: `DEBA7AB1E5EAF00D`
* PAN-ID: 1337
* Channel: 14
* Master Key: `00112233445566778899AABBCCDDEEFF`

&nbsp;

	> networkname wpantund-test
	Done
	> extpanid DEBA7AB1E5EAF00D
	Done
	> panid 1234
	Done
	> channel 14
	Done
	> masterkey 00112233445566778899AABBCCDDEEFF
	Done
	>

Now we go ahead and enable and start the thread network:

    > ifconfig up
    Done
    > thread start
    Done


If we *immediately* try to check the state, we will notice that we are
`detached`:

    > state
    detached
    Done
    >

However, if we wait a few moments and try again, we will see that we are
now the leader:

    > state
    leader
    Done
    >

To get out IPv6 addresses, we use the `ipaddr` command:

    > ipaddr
    fdde:ba7a:b1e5:0:0:ff:fe00:0
    fe80:0:0:0:0:ff:fe00:0
    fdde:ba7a:b1e5:0:558:f56b:d688:799
    fe80:0:0:0:f3d9:2a82:c8d8:fe43
    Done
    > 

As you can see, there are two link-local addresses and two mesh-local
addresses. For the purposes of this tutorial, we are going to use the
address `fdde:ba7a:b1e5:0:558:f56b:d688:799` to communicate with this
virtual device, so keep that address in mind.

### Starting `wpantund` ###

Open up the second terminal window and go to the `openthread` directory we
have already set up. We can now start `wpantund` with a command like the
following:

    $ sudo /usr/local/sbin/wpantund -o Config:NCP:SocketPath "system:examples/apps/ncp/ot-ncp 2" -o SyslogMask " -info" -o Config:TUN:InterfaceName utun6
    Jun 10 13:38:28  wpantund[95251] <Notice>: Starting wpantund 0.07.00 (Jun 10 2016 13:15:23) . . .
    Jun 10 13:38:28  wpantund[95251] <Notice>:  SOURCE_VERSION = 0.07.00
    Jun 10 13:38:28  wpantund[95251] <Notice>:  BUILD_VERSION = 0.07.00-3-gc0ffa2a
    Jun 10 13:38:28  wpantund[95251] <Info>: Reading configuration from "/usr/local/etc/wpantund.conf" . . .
    Jun 10 13:38:28  wpantund[95251] <Notice>: Configuration file "/usr/local/etc/wpantund.conf" read.
    Jun 10 13:38:28  wpantund[95251] <Info>: set-config-param: "Config:NCP:SocketPath" = "system:examples/apps/ncp/ot-ncp 2"
    Jun 10 13:38:28  wpantund[95251] <Info>: set-config-param: "Daemon:SyslogMask" = " -info"
    Jun 10 13:38:28  wpantund[95401] <Info>: set-config-param: "Config:TUN:InterfaceName" = "utun6"
    Jun 10 13:38:28  wpantund[95251] <Notice>: Ready. Using DBUS bus ":1.17"
    Jun 10 13:38:28  wpantund[95253] <Notice>: About to exec "examples/apps/ncp/ot-ncp 2"
    Jun 10 13:38:28  wpantund[95251] <Notice>: Running as root without dropping privileges!
    Jun 10 13:38:28  wpantund[95251] <Notice>: State change: "uninitialized" -> "offline"
    Jun 10 13:38:28  wpantund[95251] <Notice>: NCP is running "OPENTHREAD/g0a65eca; Jun 10 2016 13:06:20"
    Jun 10 13:38:28  wpantund[95251] <Notice>: Driver is running "0.07.00 (0.07.00-3-gc0ffa2a; Jun 10 2016 13:15:23)"
    Jun 10 13:38:28  wpantund[95251] <Notice>: Finished initializing NCP

Note that the output details may differ a bit, but as long as you see
`Finished initializing NCP` at the end then you are in a good state.

### Using `wpanctl` to join the network ###

In the previous command, we started `wpantund`, which is in charge of
managing the network interface named `utun6`. However, that network
interface is currently down because we haven't told `wpantund` to connect
to anything. This is where `wpanctl` comes in.

`wpanctl` can be used in two different modes:

*   An interactive mode, which provides a helpful command-line interface
    with tab-completion and other goodies. (Requires `libreadline` or
    `libedit` when building)
*   A simple one-command-at-a-time mode, where you specify individual
    commands on the `wpanctl` command line.

In this tutorial we will be using the interactive mode, but you can
complete this tutorial without it by prefixing every command with `sudo
/usr/local/bin/wpanctl -I utun6`.

Open the third terminal window and start `wpanctl` for the interface
`utun6`:

    $ sudo /usr/local/bin/wpanctl -I utun6
    wpanctl:utun6>

You are how at the `wpanctl` prompt. You can type `help` to get a list of
commands:

    wpanctl:utun6> help
    Commands:
       join                       Join a WPAN.
       form                       Form a new WPAN.
       attach                     Attach/resume a previously commissioned network
       reset                      Reset the NCP
       begin-low-power            Enter low-power mode
       leave                      Abandon the currently connected WPAN.
       poll                       Poll the parent immediately to see if there is IP traffic
       config-gateway             Configure gateway
       add-route                  Add external route prefix
       remove-route               Remove external route prefix
       list                       List available interfaces.
       status                     Retrieve the status of the interface.
       permit-join                Permit other devices to join the current network.
       scan                       Scan for nearby networks.
       getprop                    Get a property.
       setprop                    Set a property.
       begin-net-wake             Initiate a network wakeup
       host-did-wake              Perform any host-wakeup related tasks
       cd                         Change current interface (command mode)
       quit                       Terminate command line mode.
       help                       Display this help.
       clear                      Clear shell.

    wpanctl:utun6>

For individual commands, you can get help by typing in the command and
adding "--help":

    wpanctl:utun6> getprop --help
    Syntax:
       getprop [args] <property-name>
    Options:
       -h/--help                 Print Help
       -t/--timeout              Set timeout period
       -a/--all                  Print all supported properties
       -v/--value-only           Print only the value of the property

    wpanctl:utun6>

Let's check the status of our interface:

    wpanctl:utun6> status
    utun6 => [
        "NCP:State" => "offline"
        "Daemon:Enabled" => true
        "NCP:Version" => "OPENTHREAD/g0a65eca; Jun 10 2016 13:06:20"
        "Daemon:Version" => "0.07.00 (0.07.00-3-gc0ffa2a; Jun 10 2016 13:15:23)"
        "Config:NCP:DriverName" => "spinel"
        "NCP:HardwareAddress" => [E2B3540590B0FD87]
    ]

    wpanctl:utun6>

From this we can see that we are `offline`. What we want to do is join the
network we previously created, so let's do a *scan*:

    wpanctl:utun6> scan
       | Joinable | NetworkName        | PAN ID | Ch | XPanID           | HWAddr           | RSSI
    ---+----------+--------------------+--------+----+------------------+------------------+------
     1 |       NO | "wpantund-test"    | 0x0539 | 14 | DEBA7AB1E5EAF00D | F1D92A82C8D8FE43 |  -20

    wpanctl:utun6>

To join this network, let's first enter our network key:

    wpanctl:utun6> set Network:Key --data 00112233445566778899AABBCCDDEEFF

    wpanctl:utun6>

Now we can join the network using the `join` command and the index of the
row from our scan command:

    wpanctl:utun6> join 1
    Joining "wpantund-test" DEBA7AB1E5EAF00D
    Successfully Joined!

    wpanctl:utun6>

A quick `status` check yields more information now:

    wpanctl:utun6> status
    utun6 => [
        "NCP:State" => "associated"
        "Daemon:Enabled" => true
        "NCP:Version" => "OPENTHREAD/g0a65eca; Jun 10 2016 13:06:20"
        "Daemon:Version" => "0.07.00 (0.07.00-3-gc0ffa2a; Jun 10 2016 13:15:23)"
        "Config:NCP:DriverName" => "spinel"
        "NCP:HardwareAddress" => [E2B3540590B0FD87]
        "NCP:Channel" => 11
        "Network:NodeType" => "leader"
        "Network:Name" => "wpantund-test"
        "Network:XPANID" => 0xDEBA7AB1E5EAF00D
        "Network:PANID" => 0x0539
        "IPv6:LinkLocalAddress" => "fe80::e0b3:5405:90b0:fd87"
        "IPv6:MeshLocalAddress" => "fdde:ba7a:b1e5::bb1:ebd6:ad10:f33"
        "IPv6:MeshLocalPrefix" => "fdde:ba7a:b1e5::/64"
    ]

    wpanctl:utun6>

We can now quit `wpanctl` and try pinging the `cli` instance.

    wpanctl:utun6> quit
    
    $ ping6 fdde:ba7a:b1e5:0:558:f56b:d688:799
    PING6(56=40+8+8 bytes) fdde:ba7a:b1e5::bb1:ebd6:ad10:f33 --> fdde:ba7a:b1e5:0:558:f56b:d688:799
    16 bytes from fdde:ba7a:b1e5:0:558:f56b:d688:799, icmp_seq=0 hlim=64 time=0.536 ms
    16 bytes from fdde:ba7a:b1e5:0:558:f56b:d688:799, icmp_seq=1 hlim=64 time=0.634 ms
    16 bytes from fdde:ba7a:b1e5:0:558:f56b:d688:799, icmp_seq=2 hlim=64 time=0.584 ms
    16 bytes from fdde:ba7a:b1e5:0:558:f56b:d688:799, icmp_seq=3 hlim=64 time=0.603 ms
    16 bytes from fdde:ba7a:b1e5:0:558:f56b:d688:799, icmp_seq=4 hlim=64 time=0.616 ms
    16 bytes from fdde:ba7a:b1e5:0:558:f56b:d688:799, icmp_seq=5 hlim=64 time=0.561 ms
    ^C
    --- fdde:ba7a:b1e5:0:558:f56b:d688:799 ping6 statistics ---
    6 packets transmitted, 6 packets received, 0.0% packet loss
    round-trip min/avg/max/std-dev = 0.536/0.589/0.634/0.033 ms



[1]: https://github.com/openthread/wpantund/blob/master/INSTALL.md#wpantund-installation-guide
[2]: https://github.com/openthread/openthread/tree/a403e41455cf22cdc73de92534378e1e65ef3cc9