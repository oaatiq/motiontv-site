---
title: MotionTV privacy policy
permalink: /privacy/
---

# MotionTV privacy policy

_Effective 30 December 2026._

MotionTV is an app for watching TV channels from a playlist you add yourself, on Android TVs, TV
boxes, phones and tablets. It is made by **Oussama AATIQ** ("we"). This policy says what
MotionTV does with information about you. In short: **we collect nothing**. MotionTV has no account,
no advertising, no analytics and no tracking, and it never sends anything to us.

## What stays on your device

MotionTV keeps these on your device, in its own private storage, so that it can work:

- the playlists you add (their names and addresses, which may include the user name and password
  your TV provider gave you), and the channels, favorites and last channel of each, and, for an
  account with a provider, when its subscription ends, as the provider last said;
- for a provider's films and series, how far you watched each one (for Resume and Continue
  watching), which is deleted with its playlist;
- the programme guide it downloads for those channels;
- your settings, including the optional Settings PIN;
- if you use Watch on TV, the TVs and phones used with it: their names, their addresses on your home
  network, the keys by which two devices with MotionTV know each other, and which TV has your channel.
  This is not part of any backup;
- a diagnostics history: when channels started, stopped or recovered, and why. It holds the addresses of
  the channels you opened, which may include the user name and password your TV provider gave you, so
  mind who you show it to. Only the latest few hundred lines are kept, it is not part of any backup, and
  *Clear history* (Settings → Diagnostics → Technical details) deletes it.

None of this leaves your device, except as described below. Uninstalling MotionTV, or clearing its
storage in Android's settings, deletes all of it.

When you tap **Paste** while adding a playlist, MotionTV reads what you copied, on your device, only
to find a playlist link or your provider's server address, user name and password in it. It keeps
only what it fills in, and only once you add the playlist. It never reads what you copied otherwise.

If you have turned on Android's backup to your Google account, Android may include MotionTV's
settings and playlists in that backup, so they can come back on a new device. That backup is
handled by Google under your Google account, not by us, and we cannot see it.

## What MotionTV connects to

MotionTV connects to the addresses you give it and to the others named here, and to nothing else:

- **Your TV provider.** MotionTV downloads the playlist, the channels' video and sound, the
  programme guide and the channel logos from the addresses in the playlist you added, and, for a
  provider's films and series, their lists, details and posters from the addresses your provider
  gives. If you signed
  in with a server address, user name and password from your provider, MotionTV sends them to that
  server, to get your channels and guide, and asks it how your subscription stands, to show
  that in Settings. They go to nobody else, except to a TV, phone or tablet that you choose for it:
  see *Sending a playlist* and *Watch on TV* below. Like any app or browser that opens an address, this
  tells those servers your device's IP address and the name MotionTV gives itself (or the one you set in
  Settings → Preferences). What your provider does with that is covered by your provider's own terms and
  privacy policy, not by this policy. The same goes for the radio lists and stations you add.
- **Public DNS services**, unless you turn off "Help on slow Wi-Fi" in Settings → Preferences, which is
  on "Automatic" at first. To reach your provider, a device first has to look up the internet address behind the
  name of its server, and some home networks take several seconds to find it. When yours does, MotionTV
  asks Cloudflare and Google for it as well, over an encrypted connection, and uses the first answer. They receive
  that server's name and your device's IP address, but not the channel you watch, your user name or your
  password. What they do with that is covered by their own privacy policies
  ([Cloudflare](https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/),
  [Google](https://developers.google.com/speed/public-dns/privacy)). They are not asked over a VPN, nor
  with a Private DNS server that you have set on your device. On "Automatic" they are not asked either on
  a network that says it filters names itself, as AdGuard Home and Pi-hole do; "Always" asks them there
  too. While the setting is off, they are never asked.
- **The demo playlist**, if you choose "Try the demo channels" or "Use sample test playlist": it is
  downloaded from GitHub, and
  its films and test streams from the servers that publish them (Unified Streaming, the DASH Industry
  Forum, Mux and Akamai).
- **Adding a playlist from your phone.** While the "Add channels using your phone" screen (on a
  phone or tablet, "Add channels from another phone") is open, MotionTV answers on your home network
  at an address shown on its screen, protected by a random code
  that only the QR code holds. The link, or the server address, user name and password, that you
  send from your phone go straight to that TV, phone or tablet over your home network. It closes when you leave that
  screen, or after 15 minutes.
- **Sending a playlist from MotionTV on your phone to MotionTV on your TV.** If you choose "Send
  Playlist" on the phone and "Receive Playlist" on the TV, the playlist you pick (its name, its link or
  your provider's server address, user name and password, and its programme guide's address) goes
  straight from the phone to that TV over your home network, after you have confirmed it on the phone.
  The two also show each other's name (such as "Galaxy S26"). It is encrypted on the phone so that only
  that TV can read it. The TV asks before it adds the playlist, and answers on your home network only
  while its code is on the screen. Nothing of it passes through us or a server on the internet.
- **Watch on TV.** While the list of TVs is open on your phone or tablet, MotionTV asks on your home
  network which TVs are there. What it sends to the TV you choose depends on the TV:
  - *A TV with MotionTV open on it* is told which channel to play, never its address, and plays it from its own
    playlist. The two also show each other's name. All of it is encrypted so that only that TV can read it.
    The TV asks you once before a phone may choose what plays on it, and forgets the phones when you say so in
    Settings → Preferences there. While MotionTV is on a TV's screen, phones on your home network can find it.
  - *Any other TV*, by Google Cast or, on a Samsung or LG TV, by what it has built in for this, gets the
    channel's address and name, because it asks your TV provider for the channel itself. **If your provider gave you a user name and password, that address
    contains them.** It goes straight from your phone to that TV over your home network, to some TVs without
    encryption, and only when you choose that TV. Your provider then sees the TV's request as it
    would see your phone's. What the TV keeps of it is covered by its maker's privacy policy, and with
    Google Cast by Google's, not by this policy.

  Nothing of it passes through us or a server of ours.

Beyond what is said above, MotionTV passes no information on to anyone, and none of it ever comes to
us. It sells nothing, and it has no advertising or analytics libraries.

## Permissions

- **Internet and network state**: to download playlists, the guide and the channels, and to know
  when the network is back after a drop.
- **Start at boot** and **Display over other apps** (Android 10 and newer, only if you allow it):
  so that MotionTV can open itself, on the last channel, when the TV is turned on. MotionTV never
  draws over other apps.
- **Foreground service (media playback)**: on a phone or tablet, only if you turn on "Keep playing
  with the screen off", so that a channel's sound continues while the screen is off.
- **Wake lock**: to keep the device awake while a channel plays.
- **Wi-Fi multicast**: so that your phone hears the TVs at home answer when you look for one, and a TV on
  Wi-Fi with MotionTV open hears your phone ask.
- **Camera** (on a phone or tablet, only if you allow it): to read the code on your TV's screen when you
  choose "Send Playlist". What the camera sees is looked at on your phone, to find the code, and is
  neither saved nor sent. MotionTV on a TV does not use a camera.

## Children

MotionTV is not directed at children, and we do not knowingly collect information from anyone,
children included.

## Changes

If this policy changes, the new version will be published at this address with a new date.

## Contact

Questions about this policy: [aatiqoussama@gmail.com](mailto:aatiqoussama@gmail.com).
