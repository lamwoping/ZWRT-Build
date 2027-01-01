include $(TOPDIR)/rules.mk

# 官方 OpenWrt LuCI 的 filetransfer 页面（26.365.64553~5407bfc），
# 取自 OpenWrt 25.12.7 镜像
# openwrt-zte-zx279133-zte_f7005mv3-squashfs-sysupgrade_7.bin（r1-2ef57e90）。
# 上游 feed fxfall/luci 已裁掉 applications/luci-app-filetransfer，
# 所以以「预编译包」的形式随本仓库提供，后续只需替换 files/ 或改版本号。
PKG_NAME:=luci-app-filetransfer
PKG_VERSION:=26.365.64553
PKG_RELEASE:=1

PKG_LICENSE:=Apache-2.0
PKG_MAINTAINER:=OpenWrt LuCI team

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-filetransfer
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=LuCI page for IPK upload
  DEPENDS:=+luci-compat +luci-lua-runtime
  PKGARCH:=all
endef

define Package/luci-app-filetransfer/description
  Official OpenWrt LuCI file transfer page: upload files to /tmp/upload,
  download any path on the router, list and remove uploaded files.
  Uses nixio.fs (no luci-lib-fs dependency). Version 26.365.64553~5407bfc
  as shipped in OpenWrt 25.12.7.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/rootfs
	$(CP) ./files/. $(PKG_BUILD_DIR)/rootfs/
endef

define Build/Compile
endef

# 安装阶段 cwd 是 $(PKG_BUILD_DIR)，统一从 rootfs/ 子目录安装，避免 cp 到自身
define Package/luci-app-filetransfer/install
	$(CP) $(PKG_BUILD_DIR)/rootfs/. $(1)/
endef

$(eval $(call BuildPackage,luci-app-filetransfer))
