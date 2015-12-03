The IntelliPi project leverage's a software distribution process (for those who have used Linux or apt-get like facilities) similar to repository listings called **feeds**.

Borrowing liberally from the OpenWRT documentation (IntelliPi is built upon this distro/collage), a more concrete explanation of what a feed is as follows:
> In OpenWrt, a "feed" is a collection of packages which share a common location. Feeds may reside on a remote server, in a version control system, on the local filesystem, or in any other location addressable by a single name (path/URL) over a protocol with a supported feed method.

## Feeds basics
Now that you know what a feed is, feeds work like an index which can be updated and installed - while being controlled by a file which contains which feeds to receive updates from.  This file is called: `feeds.conf.default`

Which contains definitions such as:

`src-git packages https://github.com/openwrt/packages.git;for-14.07`
`#src-git luci https://github.com/openwrt/luci.git;luci-0.12`
`#src-git routing https://github.com/openwrt-routing/packages.git;for-14.07`
`#src-git telephony https://github.com/openwrt/telephony.git;for-14.07`
`src-git management https://github.com/openwrt-management/packages.git;for-14.07`
`src-git oldpackages http://git.openwrt.org/14.07/packages.git`
`#src-svn xwrt http://x-wrt.googlecode.com/svn/trunk/package`
`#src-svn phone svn://svn.openwrt.org/openwrt/feeds/phone`
`#src-svn efl svn://svn.openwrt.org/openwrt/feeds/efl`
`#src-svn xorg svn://svn.openwrt.org/openwrt/feeds/xorg`
`#src-svn desktop svn://svn.openwrt.org/openwrt/feeds/desktop`
`#src-svn xfce svn://svn.openwrt.org/openwrt/feeds/xfce`
`#src-svn lxde svn://svn.openwrt.org/openwrt/feeds/lxde`
`#src-link custom /usr/src/openwrt/custom-feed`
`src-git nonatlants https://github.com/AtlantsEmbedded/feed-nonatlants.git`
`src-git atlants https://github.com/AtlantsEmbedded/feed-atlants.git`



## Extended documentation
For more information about feeds and the functionality OpenWRT provides around this, <a href="https://wiki.openwrt.org/doc/devel/feeds">please checkout their official documentation.</a>

