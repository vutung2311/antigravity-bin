# Maintainer: Mufaro <contact@mufaro.dev>
pkgname=antigravity-bin
pkgver=2.1.1.6123990880747520
pkgrel=1
pkgdesc="Google Antigravity - Agentic Development Platform (Pre-built Binary)"
arch=('x86_64')
url="https://antigravity.google/"
license=('Proprietary')
depends=('alsa-lib' 'gtk3' 'nss' 'libxss' 'libxtst' 'xdg-utils' 'libsecret')
makedepends=('curl')
options=('!strip')

source=()
sha256sums=()

_get_latest_pkg_info() {
    # Fetch the latest release version and execution ID from the auto-updater API
    curl -sSf "https://antigravity-ide-auto-updater-974169037036.us-central1.run.app/releases" | \
        sed -E 's/^\[\{"version":"([^"]+)","execution_id":"([^"]+)".*/\1-\2/'
}

pkgver() {
    local _info
    _info=$(_get_latest_pkg_info)
    # Convert "2.0.1-5586794641752064" to "2.0.1.5586794641752064"
    echo "${_info//-/.}"
}

prepare() {
    local _info _ver _buildid _tar_url _tar_file

    _info=$(_get_latest_pkg_info)
    _ver=$(echo "$_info" | cut -d'-' -f1)
    _buildid=$(echo "$_info" | cut -d'-' -f2)
    _tar_url="https://edgedl.me.gvt1.com/edgedl/release2/j0qc3/antigravity/stable/${_ver}-${_buildid}/linux-x64/Antigravity%20IDE.tar.gz"
    _tar_file="${srcdir}/Antigravity.tar.gz"

    msg2 "Downloading latest tarball: ${_ver}-${_buildid}"
    curl -fSL -o "$_tar_file" "$_tar_url"

    msg2 "Extracting tarball..."
    mkdir -p "$srcdir/extract"
    tar -xf "$_tar_file" -C "$srcdir/extract"
}

package() {
    install -d "$pkgdir/opt/antigravity"

    local _app_dir="$srcdir/extract/Antigravity IDE"

    if [ ! -d "$_app_dir" ]; then
        error "Could not find extracted application directory"
        return 1
    fi

    cp -r "$_app_dir"/* "$pkgdir/opt/antigravity/"

    install -d "$pkgdir/usr/bin"

    # Create a bash wrapper script that launches the prebuilt binary
    cat > "$pkgdir/usr/bin/antigravity" <<'WRAPPER'
#!/bin/bash

set -euo pipefail

# Read antigravity-specific flags
codeflags=()
_flags_file="${XDG_CONFIG_HOME:-$HOME/.config}/antigravity-flags.conf"
if [[ -f "${_flags_file}" ]]; then
    while IFS= read -r line; do
        [[ "${line}" =~ ^[[:space:]]*# ]] && continue
        [[ -z "${line}" ]] && continue
        codeflags+=("${line}")
    done < "${_flags_file}"
fi

# Launch the prebuilt binary with flags
exec /opt/antigravity/antigravity-ide "${codeflags[@]}" "$@"
WRAPPER
    chmod +x "$pkgdir/usr/bin/antigravity"

    # Install the application icon
    msg2 "Installing application icon..."
    install -Dm644 "$pkgdir/opt/antigravity/resources/app/resources/linux/code.png" "$pkgdir/usr/share/pixmaps/antigravity.png"

    # Install desktop entry
    install -d "$pkgdir/usr/share/applications"
    cat > "$pkgdir/usr/share/applications/antigravity.desktop" <<EOF
[Desktop Entry]
Type=Application
Name=Antigravity
Comment=Agentic Development Platform
Exec=/usr/bin/antigravity %u
Icon=antigravity
Categories=Development;IDE;
StartupWMClass=Antigravity
MimeType=x-scheme-handler/antigravity;
X-KDE-Protocols=antigravity;
EOF
}
