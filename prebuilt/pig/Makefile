include $(TOPDIR)/rules.mk

# 预编译包（来自 Prism-RS-WZFX-2.0.0-r121.apk），保持与厂商 APK 相同的包名/版本，
# 后续升级只需替换 files/ 并同步 PKG_VERSION / PKG_RELEASE。
PKG_NAME:=pig
PKG_VERSION:=2.0.0
PKG_RELEASE:=121

PKG_LICENSE:=GPL-2.0
PKG_MAINTAINER:=WZFX

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/pig
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Prism-RS (Prism Rs) prebuilt
  DEPENDS:=+curl +ca-bundle
  PROVIDES:=pig-any
endef

define Package/pig/description
  Prebuilt Prism-RS (WZFX) package: Concord/Mihomo routing core and
  LuCI "Prism Rs" management pages, repackaged from Prism-RS-WZFX apk.
endef

define Package/pig/conffiles
/etc/config/rs_selfproxy_detect
/etc/prism-rs/cn_ipv4.txt
/etc/prism-rs/cn_ipv6.txt
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./files/. $(PKG_BUILD_DIR)/
endef

define Build/Compile
endef

define Package/pig/install
	$(CP) $(PKG_BUILD_DIR)/. $(1)/
endef

$(eval $(call BuildPackage,pig))