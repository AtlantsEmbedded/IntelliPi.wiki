The IntelliPi project leverage's a software distribution process (for those who have used Linux or apt-get like facilities) similar to repository listings called **feeds**.

Borrowing liberally from the OpenWRT documentation (IntelliPi is built upon this distro/collage), a more concrete explanation of what a feed is as follows:
> In OpenWrt, a "feed" is a collection of packages which share a common location. Feeds may reside on a remote server, in a version control system, on the local filesystem, or in any other location addressable by a single name (path/URL) over a protocol with a supported feed method.

## Feeds basics
Now that you know what a feed is, feeds work like an index which can be updated and installed - while being controlled by a file which contains which feeds to receive updates from.  This file is called: `feeds.conf.default`

Which contains definitions such as:

`src-git packages https://github.com/openwrt/packages.git;for-14.07`
`src-git management https://github.com/openwrt-management/packages.git;for-14.07`
`src-git oldpackages http://git.openwrt.org/14.07/packages.git`
`src-git nonatlants https://github.com/AtlantsEmbedded/feed-nonatlants.git`
`src-git atlants https://github.com/AtlantsEmbedded/feed-atlants.git`

These feeds once updated and installed through the following commands, let the menuconfig utility know which software/features are able to be built and installed into your IntelliPi image.

`./scripts/feeds update -a`
`./scripts/feeds install -a`

## Extended documentation
For more information about feeds and the functionality OpenWRT provides around this, <a href="https://wiki.openwrt.org/doc/devel/feeds">please checkout their official documentation.</a>

