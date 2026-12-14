# SPDX-License-Identifier: Apache-2.0
#
# Local in-tree package: stuntman STUN client (jselbie/stunserver 1.2.17).
# natmap's CGNAT hole punching setup needs it to learn a WAN interface's
# NAT type and external address/port mapping.
#
# The source tarball is the upstream commit
#   1582042ca33f747f88101fbadec4944714aa8bbb (v1.2.17)
# with one change: the upstream top level Makefile was replaced by the one
# under src/ here, because upstream invokes $(CXX)/$(AR) from the plain
# environment and would otherwise build with the host compiler. The four
# subdirectories keep their upstream Makefiles.

include $(TOPDIR)/rules.mk

PKG_NAME:=stuntman
PKG_VERSION:=1.2.17
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_HASH:=ab16855eb7dc27b5d65bf84366946473f548d977bbf8becc18a668a67c6e8c53
PKG_SOURCE_URL:=https://github.com/jselbie/stunserver/archive/1582042ca33f747f88101fbadec4944714aa8bbb

PKG_BUILD_DEPENDS:=boost/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-lto

PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=MOSS

include $(INCLUDE_DIR)/package.mk

# commonincludes.hpp only needs header-only Boost (shared_ptr, scoped_ptr,
# scoped_array, assert, crc); no compiled Boost library is linked.
MAKE_FLAGS += \
	CXX="$(TARGET_CXX)" \
	AR="$(TARGET_AR)" \
	RANLIB="$(TARGET_RANLIB)" \
	BOOST_INCLUDE="-I$(STAGING_DIR_HOSTPKG)/include" \
	OPENSSL_INCLUDE="-I$(STAGING_DIR)/usr/include"

define Package/stuntman-client
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=STUN client for NAT discovery (stuntman)
  URL:=https://github.com/jselbie/stunserver
  DEPENDS:=+libstdcpp +libopenssl
endef

define Package/stuntman-client/description
 STUN client from the stuntman project. Discovers an interface's external
 address/port mapping and its NAT filtering behaviour; used together with
 natmap and full-cone NAT.
endef

define Build/Compile
	+$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) $(MAKE_FLAGS) all
endef

define Package/stuntman-client/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/client/stunclient $(1)/usr/bin/stunclient
endef

$(eval $(call BuildPackage,stuntman-client))
