# Maintainer: Martin Braun <martin-braun@w9mail.com>
pkgname=t2saild
pkgver=0.2.1
pkgrel=1
pkgdesc="Shell daemon for T2 Mac battery sail control with OpenRC service definition"
arch=('x86_64')
url='https://github.com/martin-braun/t2saild'
license=('GPL3')
depends=('findutils' 'util-linux' 'cpupower')
source=('t2saild' 't2saild.initd' 't2saild.confd' 'Makefile')
sha256sums=('733b7464cc0b04892f9df9e69498200e952cf235d087ace67cfd2acde8c2abe7'
            '93d0af471ca3fe59020e92c8d396f4099d4f9cdf1a520108d4396eea2e334c7d'
            '8031360dc078bb9169f873e0148d52064fecac0a02bd8e7ddfafcbaa9d62e177'
            '5e54861c28779de1e6f24a023a847f29830f7bb15287b92fcb91834fb44a01da')
backup=('etc/conf.d/t2saild')

package() {
    make DESTDIR="$pkgdir" install
}
