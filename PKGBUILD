pkgname=freemono-nerd
pkgver=20120503.3.5.1
pkgrel=2
pkgdesc='GNU FreeFont with Nerd Fonts icons in FreeMono'
arch=('any')
url='https://github.com/kurumihere/freemono-nerd'
license=('GPL-3.0-or-later' 'custom')
makedepends=('fontforge' 'python-fonttools' 'unzip')
options=('!strip' '!debug')
provides=('gnu-free-fonts=20120503-9' 'ttf-freefont' 'ttf-font')
conflicts=('gnu-free-fonts' 'ttf-freefont')
_freefont=20120503
_nerdfonts=3.5.1
source=("https://ftp.gnu.org/gnu/freefont/freefont-otf-${_freefont}.tar.gz"
        "https://ftp.gnu.org/gnu/freefont/freefont-ttf-${_freefont}.zip"
        "FontPatcher-${_nerdfonts}.zip::https://github.com/ryanoasis/nerd-fonts/releases/download/v${_nerdfonts}/FontPatcher.zip"
        '65-freemono-nerd.conf')
sha256sums=('3a6c51868c71b006c33c4bcde63d90927e6fcca8f51c965b8ad62d021614a860'
            '7c85baf1bf82a1a1845d1322112bc6ca982221b484e3b3925022e25b5cae89af'
            '42bcb32145499a35732274c7fc48deb434ad0d2e0e118f98527c1479c6fa251a'
            '8e43f6312d342ebd8b39114ea36b87c478c9a669a2e93b8da01a9b3c02cd2cf7')

build() {
  mkdir -p patched
  printf '%s\0' "freefont-${_freefont}"/FreeMono*.{otf,ttf} |
    xargs -0 -P "$(nproc)" -I '{}' \
      python font-patcher --complete --careful --quiet --outputdir patched '{}'
}

package() {
  local fonts="$pkgdir/usr/share/fonts/gnu-free"
  local licenses="$pkgdir/usr/share/licenses/$pkgname"

  install -Dm644 -t "$fonts" patched/*.otf "freefont-${_freefont}"/Free{Sans,Serif}*.otf
  install -Dm644 -t "$licenses/freefont" "freefont-${_freefont}"/{COPYING,AUTHORS,CREDITS}
  find src/glyphs -type f \( -iname 'license*' -o -iname 'ofl*' -o -iname 'copying*' \) \
    -exec install -Dm644 '{}' "$licenses/nerd-fonts/{}" \;

  install -Dm644 65-freemono-nerd.conf "$pkgdir/usr/share/fontconfig/conf.avail/65-freemono-nerd.conf"
  install -d "$pkgdir/etc/fonts/conf.d"
  ln -s /usr/share/fontconfig/conf.avail/65-freemono-nerd.conf "$pkgdir/etc/fonts/conf.d/65-freemono-nerd.conf"
}
