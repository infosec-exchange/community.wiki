## How to get an RSS feed of your Mastodon timeline

RSS feed is a built-in feature:

https://infosec.exchange/users/{your.username}.rss
This works for any user, not just your own, and doesn't require authentication.

## Where can I read or learn more about Mastodon?

Many places, but try:

* [Fedi.Tips](https://fedi.tips/) by : [@feditips@mstdn.social](https://mstdn.social/@feditips)an informal, unofficial guide for non-technical people who want to use Mastodon and the wider Fediverse.
* [Guide to Mastodon](https://github.com/joyeusenoelle/GuideToMastodon/) by [@Noelle@elekk.xyz](https://elekk.xyz/@noelle): 40+ Q&A and growing; written in an accessible style and including some important history about Mastodon culture which would otherwise not be obvious

## How do I get verified on Mastodon?

Mastodon doesn't have the same concept of verified accounts that Twitter does (or did until radical changes to Twitter's verification system were announced piecemeal on Twitter in early November 2022[1)](https://wiki.infosec.exchange/doku.php?id=wiki:faqs:verification#fn__1)).

You can add the Twitter-style verification icon to your profile by adding :verified: to the end of your display name, but anyone can do this, and proves authenticity just as much as adding a smiley face or any other emoji to your display name, i.e. it's fun but it doesn't prove anything at all.

### If there's no verified accounts, how will people know it's really me?

You can add verified links to websites controlled by you:

* Your personal website
* Your personal or professional GitHub profile
* etc.

To do this, you must [add a specially-formatted link to your Mastodon profile](https://wiki.infosec.exchange/doku.php?id=faqs:verify_profile_metadata_url) on the page you wish to verify.

## How to verify yourself with keybase.io

[Keybase](https://keybase.io/) is a key directory that maps social media identities to encryption keys (including, but not limited to PGP keys) in a publicly auditable manner[1)](https://wiki.infosec.exchange/doku.php?id=wiki:faqs:verify_with_keybase_io#fn__1).

### Mastodon support removed after Zoom acquired Keybase

In the past, Mastodon was integrated with Keybase. However, the integration code with Keybase was removed from the Mastodon codebase in November 2020[2)](https://wiki.infosec.exchange/doku.php?id=wiki:faqs:verify_with_keybase_io#fn__2)[3)](https://wiki.infosec.exchange/doku.php?id=wiki:faqs:verify_with_keybase_io#fn__3), after Zoom bought Keybase in May 2020[4)](https://wiki.infosec.exchange/doku.php?id=wiki:faqs:verify_with_keybase_io#fn__4).

The Mastodon integration code still exists in Keybase. However, Keybase, isn't being updated which is a reason to consider no longer using it.

### Workaround to continue to use Keybase with Mastodon

To create a verified Keybase link on Mastodon, you just need to link to an HTML file with the [standard verification tag](https://wiki.infosec.exchange/doku.php?id=faq:verify_profile_metadata_url) somewhere in your public Keybase directory tree[5)](https://wiki.infosec.exchange/doku.php?id=wiki:faqs:verify_with_keybase_io#fn__5)1:

1. On Keybase, create an HTML file in your ./public/ directory (I chose proofs/mastodon.html)
1. Add the standard verification tag somewhere in the HTML, e.g. `<a rel="me" href="https://infosec.exchange/@tychotithonus">Mastodon</a>`
1. Navigate in the browser to the *raw* public view (username.keybase.pub) of the file (and you might want to view source to make sure that the “me” rel tag is there): `https://[keybase-username].keybase.pub/path/to/file.html`
1. Use that link as your Keybase link in your Mastodon profile.

A bit hack-y … but it works!