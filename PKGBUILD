# Maintainer: MicLeh <micleh at proton me>
# Uses the unpacked-linux tarball from GitHub releases (no signature validation needed)
pkgname=tutanota-desktop-unpacked
pkgver=377.261215.0
pkgrel=1
pkgdesc="The desktop client for Tutanota, the secure e-mail service. (GitHub tarball build)"
arch=('x86_64')
url="https://tuta.com/secure-email"
license=('GPL-3.0-or-later')
depends=(
  'alsa-lib'
  'gtk3'
  'libsecret'
  'nss'
)
source=("tutanota-desktop-${pkgver}-unpacked-linux.tar.gz::https://github.com/tutao/tutanota/releases/download/tutanota-desktop-release-${pkgver}/tutanota-desktop-${pkgver}-unpacked-linux.tar.gz"
        "tutanota-desktop.desktop")
sha256sums=('3739f082e1ae3750ce97f655907d937efee63503c91791cf72a8cbc8968d0beb'
            '61b9b3e2e5b909d04cd852251744ae0a577cda0d073d6b02bdad472454a75afa')

package() {
  local _install_dir="/opt/tutanota-desktop-unpacked"

  install -d "$pkgdir$_install_dir"
  cp -av linux-unpacked/* "$pkgdir$_install_dir/"
  chmod 4755 "$pkgdir$_install_dir/chrome-sandbox"

  install -d "$pkgdir/usr/bin"
  ln -s "$_install_dir/tutanota-desktop" "$pkgdir/usr/bin/"

  install -Dm644 "$srcdir/tutanota-desktop.desktop" -t "$pkgdir/usr/share/applications/"

  install -Dm644 linux-unpacked/resources/icons/icon/64.png \
    "$pkgdir/usr/share/icons/hicolor/64x64/apps/tutanota-desktop.png"
  install -Dm644 linux-unpacked/resources/icons/icon/512.png \
    "$pkgdir/usr/share/icons/hicolor/512x512/apps/tutanota-desktop.png"
}
