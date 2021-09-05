# Neırssi

Neırssi is a modular text mode chat client mostly compatible with [Irssi](https://irssi.org). You can use it to chat on [IRC](https://en.wikipedia.org/wiki/Internet_Relay_Chat).

Neırssi is my personal take on what Irssi could look like.

* [Getting the software](#getting-the-software)
  * [Compiling](#compiling)
  * [Binary packages](#binary-packages)
* [New users](#new-users)
  * [New to IRC](#new-to-irc)
  * [First start](#first-start)
  * [Leaving](#leaving)
  * [Connecting to a Network](#connecting-to-a-network)
  * [Nickname registration](#nickname-registration)
  * [Joining a channel](#joining-a-channel)
  * [Changing windows](#changing-windows)
  * [Removing clutter](#removing-clutter)
  * [Adding a new network](#adding-a-new-network)
  * [Multiple networks](#multiple-networks)
  * [Other guides](#other-guides)
  * [Online help](#online-help)
  * [About Scripts](#about-scripts)
* [Neırssi 1.3.0](#neırssi-130)
  * [Major news coming from Irssi 1.2.3](#major-news-in-neırssi-130-coming-from-irssi-123)

If you are stuck at any point, feel free to come to the IRC channel `#irssi` on the Libera Chat network and ask for assistance. While Neırssi is not yet working, you can use [the Libera Chat Webchat](https://web.libera.chat/#irssi).

## Getting the software

Neırssi runs on Unix-like systems. If you download the source code, you have to compile it. If you do not want to compile it, you can try binary packages.

Current pre-release source code download:

Download: http://anti.teamidiot.de/static/nei/irssi-1.3.0-pre4.tar.xz  
Signature: http://anti.teamidiot.de/static/nei/irssi-1.3.0-pre4.tar.xz.asc

You should verify the signature file using `gpg --verify` to make sure that the download was not tampered with. My key ID can be found on my [Github main page](https://github.com/ailin-nemui/).

Alternatively, the current Git development source can be found [on Github](https://github.com/ailin-nemui/irssi).

### Compiling

You need [Ninja](https://ninja-build.org/) 1.5 and [Meson](https://mesonbuild.com/) 0.49

Then you type the following commands in your shell:

```shell
tar xJf irssi-*.tar.xz
cd irssi-*
meson Build
ninja -C Build && sudo ninja -C Build install
```

Some more details can be found in the [INSTALL](https://github.com/ailin-nemui/irssi/blob/master/INSTALL) file.

### Binary packages

I plan to create binary builds for popular Linux distributions (Debian, Fedora) using the [openSUSE Build Service](https://build.opensuse.org/). These can be installed with root permissions using the distribution package manager.

You can find an automated build of the current Git sources together with the Build Service-provided installation instructions on https://software.opensuse.org/download.html?project=home:ailin_nemui:irssi-git-an;package=irssi-git-an

## New users

### New to IRC

Internet Relay Chat was created in 1988 and has hardly changed. It can be used to exchange text messages (one message = single line) with other people, either privately (called query, PM, private message, MSG) or in a room (channel). Pictures are shared by uploading them to a temporary host like https://uguu.se/ and then pasting the HTTP links. Code snippets or longer texts are shared by pasting them to a Pastebin like https://paste.opensuse.org/ and then sharing the HTTP link.

IRC does not have message history. You can only receive replies while your computer is turned on and connected to the channel you want to follow. Some people run their IRC programs on remote servers for that reason.

IRC is organised into networks. Each network consists of many servers. It (mostly) does not matter which server you connect to as long as it belongs to the network you want to use. Neırssi supports connections to many networks at the same time.

Each network contains many channels, rooms that are often dedicated to discussing a specific topic. You can find many channels on https://netsplit.de/ or using a search engine with the keyword "IRC". Neırssi supports joining many channels at the same time.

There is a rather large IRC network catering to free and open-source software and peer directed projects at https://libera.chat/ and a smaller one at https://www.oftc.net/ -- many free software projects still have support channels on these IRC networks (although some have moved to Matrix or proprietary platforms like Discord).

### First start

After (compiling and) installing Neırssi, to start it, open a shell (Terminal) and type:

```
irssi
```

You should be greeted by a blinking cursor behind `[(status)]`. You are now in the status window of Neırssi. Window is the Irssi name for what you might nowadays call a "Web browser tab".

If you want, you can pick a nick name (handle) that will be shown to others reading your messages now, by typing

```
/set nick whatyouwant
```

Each command or message can be sent by pressing Enter. Commands in Neırssi start with a `/`. If there is no `/`, then the line that you wrote will be sent as a message to the channel that you have open, for everyone to see.

#### Leaving

Type `/quit` to get out of Neırssi.

### Connecting to a network

Neırssi comes with some predefined networks. You can see the current list of networks by typing

```
/network
```

(the list will be shown in your status window)

To connect to one of the networks in the list, type `/connect networkname`, for example:

```
/connect liberachat
```

You should see several messages scroll by. After a while, you should be connected to the Libera Chat network.

#### Nickname registration

Many IRC networks (but not all) offer a way to register a user account. Sometimes (but not on all networks) the account registration also includes reserving a nick for you. *How* to register also differs by network. Some _channels_ only allow users with registered accounts to join them, so it may be very important for you to register a user account.

User accounts are always specific to a network.

For the Libera Chat network, you can find instructions how to register and set up your account with Neırssi on https://github.com/shabble/irssi-docs/wiki/liberachat#configure-sasl-automated-log-in

### Joining a channel

Once you are connected to a network, you can join channels by typing `/join #channelname`, for example:

```
/join #irssi
```

Now, a new window will open and you can send messages to the channel.

#### Changing windows

You can change between windows using the `Ctrl`+`n` or `Ctrl`+`p` keys, or--if your terminal is configured properly--using `Alt`+`1`, `Alt`+`2`, ...

#### Removing clutter

By default, Irssi shows when someone joins or leaves a channel. These messages can waste a lot of lines and obscure the actual chat. To hide them, type

```
/window hidelevel +joins +parts +quits
```

To get them back

```
/window hidelevel -joins -parts -quits
```

If you want to hide them by default, `/set window_default_hidelevel hidden joins parts quits`

### Adding a new network

If you want to join a network that is not there, you first need to find at least one server of that network. Let's say you have found the room [#hackint](https://netsplit.de/channels/details.php?room=%23hackint&net=hackint) on netsplit.de and want to join it. Then you can find that the [server](https://netsplit.de/servers/?net=hackint) is irc.hackint.org, port 6697, SSL (TLS) on. To add it to Neırssi, use the commands:

```
/network add hackint
/server add -tls -network hackint irc.hackint.org 6697
```

Then, you can connect to the newly added network with

```
/connect hackint
```

#### Multiple networks

If you are connected to multiple networks, you can change which one you are "talking" to (which one to send commands) by using the `Ctrl`+`x` key in the status window.

### Other guides

https://irssi.org/documentation/startup/

### Online help

Most /commands have a help page, you can read it with

```
/help commandname
```

or on https://irssi.org/documentation/help/

The settings that can be changed with /SET are described on https://irssi.org/documentation/settings/ -- the settingshelp [script](#scripts) can be used to read it from within `/help`

### About Scripts

You can pimp your Neırssi by installing scripts. Many Perl scripts written by other Irssi users can be found on https://scripts.irssi.org/

Most of them should be compatible with Neırssi (but some may not, also see the Full Change log for some incompatible ones)

## Neırssi 1.3.0

Neırssi 1.3.0 is based on code in the Irssi Git, plus some more commits in my branch here. There have been 555 commits since Irssi 1.2.0. All fixes of Irssi 1.2.3 are also included in Neırssi 1.3.0.

Yet, there are still many bugs in Irssi which will not be fixed in Irssi 1.3.0. And there are many desirable features which will not be implemented in Irssi 1.3.0.



For the development process, I tried to follow the unofficial [Roadmap](https://github.com/shabble/irssi-docs/wiki/Roadmap) as good as possible.

> This release wouldn't be possible without all the people: Alex Shafer, Berker Peksag, Claes Nästén, Dan Collins, David Gall, Dennis Pentmeier, DFrostByte, Doug Freed, dx, ffrogman, Francis Mteo, Guntbert Reiter, Heikki Orsila, Jacob V. Rasmussen, Jari Matilainen, Jessica Sophie Porter, Joseph Bisch, Lauri Tirkkonen, Marcus "Teschi" Prinz, Marius Gedminas, Mathis Beer, Michael Hansen, Mike Quin, Misty De Meo, Nia Alarie, Nutchanon Wetchasit, Pinguin1234, Rene Kita, Sergey Valentey, Shivaram Lingamneni, Thomas Stagner, Will Storey, Zero King


In other news, Ticho is working on a Matrix plug-in for Irssi at https://codeberg.org/ticho/irssi-matrix/ -- maybe some more people can help out? It is likely that this effort might require additional fixes inside Irssi, too.

On a personal note, I have been--and will foreseeably continue to-- scratch my own itches and sometimes also those of others, as good as I can, in my spare time. However, that time is scarce and scarcer. Irssi could benefit from more contributions :-)

Special thanks to Jari Matilainen for helping me test the pre releases.

### Major news in Neırssi 1.3.0 coming from Irssi 1.2.3

There are some breaking changes mentioned below.

- Several [IRCv3](https://ircv3.net/) features were added: extended-join (tracks account names on join), setname, account-notify, invite-notify, away-notify, chghost, (message-tags are received--and ignored), server-time

  These features are hidden behind /SETs: show_extended_join, away_notify_public, show_account_notify, show_server_time

- Accounts are tracked with WHOX on join

- There is a script for using IRCv3 account-tag at http://anti.teamidiot.de/static/nei/*/Code/Irssi/account_expando.pl  -- it should be able to completely replace Freenode's identify-msg (using account-tag, WHOX, and extended-join)

- TLS connections now default to certificate verification

- The display system now renders formats on the fly. That means something will happen if you change the theme and do /SCROLLBACK REDRAW

  It also means that some scripts such as nickcolor.pl are now broken. Apart from using nickcolor_expando.pl, trilkk also published a replacement script at https://github.com/trilkk/irssi-colored-nicks

- /IGNORE ... NOHILIGHT can be used to ignore some hilights

- Unignore time is shown in /IGNORE output

- irc_op_public messages should now trigger hilights

  However, you can also try the script http://anti.teamidiot.de/static/nei/*/Code/Irssi/no_opmsg.pl to get rid of this message type when you are frequently using +mz channels on Libera.Chat

- Scripts can use module formats using ...->format_create_dest(...)->printformat_module("module", "format", args...) -- no more CORE::GLOBAL::caller hacks

- The Build System was ported to Meson

- Some function names were corrected, module authors please take note.

[Full Change log](https://github.com/shabble/irssi-docs/wiki/Irssi-1.3.0-pre-release-notes#full-change-log)

