<picture>
  <source media="(prefers-color-scheme: dark)" srcset="branding/cablebag-logo.svg">
  <img src="branding/cablebag-logo-on-light.svg" alt="Cablebag" height="64">
</picture>

[![Latest release](https://img.shields.io/github/v/release/maferick/cablebag?style=flat&label=release)](https://github.com/maferick/cablebag/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/maferick/cablebag/ci.yml?branch=main&style=flat&label=CI)](https://github.com/maferick/cablebag/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-2e8b57?style=flat)](LICENSE)

Cablebag is a remote access app for Windows. Your SSH, Remote Desktop, VNC and web sessions open as tabs in one
window, with all your servers in a folder tree beside them. It is free and open source, and there is no account to
make.

It is for people who look after a lot of servers, often for more than one customer, and for anyone with a home lab.
If you have used MobaXterm or mRemoteNG, you will know your way around.

![Two SSH sessions side by side, with the session tree on the left and the remote files of the first server on the right](assets/screenshot.png)

[Download the latest release](https://github.com/maferick/cablebag/releases/latest) ·
[Getting started](https://github.com/maferick/cablebag/wiki/Getting-started) ·
[User guide](https://github.com/maferick/cablebag/wiki) ·
[Questions and ideas](https://github.com/maferick/cablebag/discussions)

## Install

You need Windows 10 or 11. Download `Cablebag_<version>_x64-setup.exe` from the
[latest release](https://github.com/maferick/cablebag/releases/latest) and run it. It asks whether to install for
you only or for everyone on the PC.

Windows will probably warn you with "Windows protected your PC", because the installer has no code-signing
certificate yet. Choose **More info**, then **Run anyway**. On a work PC your IT department may have blocked that,
and then only they can allow it. [Code signing policy](#code-signing-policy) says where this stands.

Remote Desktop tabs also need Microsoft's
[.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64). Everything else works without it.

Coming from another tool? Cablebag imports your sessions from MobaXterm, PuTTY, KiTTY, WinSCP, your OpenSSH config
and `.rdp` files, and bookmarks from Chrome, Edge and Firefox. Passwords are not imported.

To roll it out to many PCs, with Intune for example, run the installer with `/S /AllUsers`.

## WireGuard per session

A normal VPN client connects your whole PC. That gets awkward when two customers both use 10.0.0.0/24: you can only
have one of them connected, and a tab you left open for customer A may now be talking to a machine at customer B.

In Cablebag you give a customer's folder its own WireGuard network, and only the sessions in that folder use it. Both
customers can be open at the same time, even with identical addresses. Windows itself doesn't notice: there is no
network adapter, no route and no need for admin rights.

![The Tunnels page with two WireGuard networks that use the same addresses, one of them connected](assets/wireguard-networks.png)

You can import the `.conf` you already have. It works for SSH, SFTP, Remote Desktop, VNC, Telnet, PowerShell over HTTPS,
Proxmox and web pages. [More about WireGuard in Cablebag](https://github.com/maferick/cablebag/wiki/WireGuard-per-session)

## Web tabs

Much of the work is in web pages these days: the firewall, the hypervisor, the Microsoft 365 admin centre. Those can be
tabs too. Each customer gets a browser profile with its own logins, so you can be signed in to two tenants, or two
Teams, side by side. Every profile has a colour, which you see on the tab and down the side of the page.

![A web tab in the Contoso profile, marked in blue, next to a tab in the Northwind profile, marked in green](assets/web-tabs.png)

Sites you always need can be pinned to the left edge, where they show their unread count.
[More about web tabs](https://github.com/maferick/cablebag/wiki/Web-tabs)

## What else it does

For connections there is SSH with jump hosts, tunnels and X11, and also Remote Desktop, VNC, Telnet, serial ports, SFTP,
FTP, PowerShell remoting, WSL and local shells. You can put tabs next to each other, and Ctrl+K finds any session or
connects to `user@host` straight away.

An SSH tab can show the server's files beside the terminal. Drag files in from Explorer, or double-click a text file to
edit it. You see what changed before it is saved, and the old version is kept.

A Proxmox server appears as a folder with its machines in it, and you can start them, take snapshots or open a console
from there. On a server with Docker, Cablebag lists the containers with their logs and compose files, over the SSH
connection you already have.

When you have thirty servers and one question, "Run on many servers" sends one command to a whole folder and shows the
answers side by side. There is a network scanner and a port scanner as well, along with macros and Wake on LAN.

Passwords can stay in the vault you already use: Vaultwarden or Bitwarden, Proton Pass, CyberArk or Delinea Secret Server.
Otherwise Cablebag keeps them on your PC, encrypted under your Windows account. If you work on more than one PC, sessions
and settings can sync through a private git repository of your own, encrypted and without the passwords.

There is also an AI assistant, which does nothing until you connect it to an AI service that speaks the OpenAI API, such as
your own Ollama. It can look into a problem on a server with commands that only read, and it asks before it changes
anything. You can loosen that so it only asks before the dangerous things, or never set it up at all.

The [user guide](https://github.com/maferick/cablebag/wiki) has a page about each of these, and all the
[keyboard shortcuts](https://github.com/maferick/cablebag/wiki/Keyboard-shortcuts).

## What to know before you rely on it

- Cablebag is young and changes often. The [changelog](CHANGELOG.md) says what is new in each version.
- CyberArk and Delinea support was written from their documentation, without a system of either to test on. If you use one
  of them, a report of what works and what doesn't would help a lot.
- Releases are for Windows only. You can build it on Linux yourself, without Remote Desktop tabs. macOS is not supported.
- Updates install with one click from inside the app. If you are an administrator on your PC, Windows asks for permission
  each time.

## Help, bugs and ideas

If something goes wrong, use **Report a problem** in Cablebag, under Settings, About Cablebag. It fills in GitHub's bug
form for you, with anything that looks like a password removed, and you read it before you send it. The
[troubleshooting page](https://github.com/maferick/cablebag/wiki/Troubleshooting-and-FAQ) covers the usual problems.

Questions and ideas are welcome in [Discussions](https://github.com/maferick/cablebag/discussions), and pull requests too:
[CONTRIBUTING.md](CONTRIBUTING.md) explains how to build Cablebag and what to check first. Please report security problems
privately, as described in [SECURITY.md](SECURITY.md). [ACCESSIBILITY.md](ACCESSIBILITY.md) says what works with only a
keyboard or with a screen reader, and what doesn't yet.

## Privacy

Cablebag has no accounts, no statistics and no tracking. This program will not transfer any information to other networked
systems unless you ask it to, with one exception: it asks GitHub whether there is a newer version. You can turn that off
in Settings, About Cablebag.

Your sessions and web tabs connect to the servers and sites you open. The assistant, sync and password vaults only talk to
the service you set up yourself. Before the assistant sends text, it hides the passwords it knows and anything that
looks like a key.

## Code signing policy

The Windows installer is not signed with a code-signing certificate yet. The plan is free signing through the
[SignPath Foundation](https://signpath.org), which takes on projects once they are better known. Until then, each release
is checked with Microsoft Defender before it is published. Signed releases will carry this credit: free code signing
provided by [SignPath.io](https://signpath.io), certificate by [SignPath Foundation](https://signpath.org).

- Committers and reviewers: [maferick](https://github.com/maferick). Changes from anyone else come in through pull
  requests that are reviewed before they are merged.
- Approvers: [maferick](https://github.com/maferick) will approve every signing request, one by one.

GitHub builds each release on its own servers from the source in this repository ([release.yml](.github/workflows/release.yml)).
Updates carry a separate Cablebag signature, and an installed copy refuses an update without it.

## Licence

Cablebag is under the [MIT licence](LICENSE), for private use and for work. If you publish a changed version, please give it
a name of its own, so nobody mistakes it for this one.

The open-source parts inside keep their own licences. So does VcXsrv (GPL-3.0), the X server that comes with the installer
to show Linux windows. They are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
