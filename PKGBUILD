# Maintainer: Mufaro <contact@mufaro.dev>
pkgname=antigravity-bin
pkgver=1.23.2.1776332190
_electronversion=39
pkgrel=1
pkgdesc="Google Antigravity - Agentic Development Platform (Pre-built Binary)"
arch=('x86_64')
url="https://antigravity.google/"
license=('Proprietary')
depends=("electron${_electronversion}" 'xdg-utils')
makedepends=('curl')
options=('!strip')

_repo_base="https://us-central1-apt.pkg.dev/projects/antigravity-auto-updater-dev"
_packages_url="${_repo_base}/dists/antigravity-debian/main/binary-amd64/Packages"

source=()
sha256sums=()

_get_latest_pkg_info() {
    # Parse the Packages file and find the latest antigravity entry by version.
    # Outputs: VERSION FILENAME SHA256 (space-separated)
    curl -sSf "${_packages_url}" | awk '
        /^Package: antigravity$/ { in_pkg=1; ver=""; fn=""; sha=""; next }
        in_pkg && /^Version: / { ver=$2; next }
        in_pkg && /^Filename: / { fn=$2; next }
        in_pkg && /^SHA256: / { sha=$2; next }
        in_pkg && /^$/ {
            if (ver != "" && fn != "" && sha != "") {
                print ver " " fn " " sha
            }
            in_pkg=0
        }
        END {
            if (in_pkg && ver != "" && fn != "" && sha != "") {
                print ver " " fn " " sha
            }
        }
    ' | sort -V -k1,1 | tail -n 1
}

pkgver() {
    local _info
    _info=$(_get_latest_pkg_info)
    local _debver
    _debver=$(echo "$_info" | cut -d' ' -f1)
    # Convert DEB version "1.20.6-1773708602" to AUR-compatible "1.20.6.1773708602"
    echo "${_debver//-/.}"
}

prepare() {
    local _info _filename _sha256 _deb_url _deb_file

    _info=$(_get_latest_pkg_info)
    _filename=$(echo "$_info" | cut -d' ' -f2)
    _sha256=$(echo "$_info" | cut -d' ' -f3)
    _deb_url="${_repo_base}/${_filename}"
    _deb_file="${srcdir}/antigravity.deb"

    msg2 "Downloading latest .deb: ${_filename}"
    curl -fSL -o "$_deb_file" "$_deb_url"

    msg2 "Verifying SHA256 checksum..."
    echo "${_sha256}  ${_deb_file}" | sha256sum -c -

    msg2 "Extracting .deb..."
    mkdir -p "$srcdir/deb-extract"
    cd "$srcdir/deb-extract"
    ar x "$_deb_file"

    # Extract the data archive (could be data.tar.xz, data.tar.gz, data.tar.zst, etc.)
    local _data_tar
    _data_tar=$(ls data.tar.* 2>/dev/null)
    if [ -z "$_data_tar" ]; then
        error "Could not find data.tar.* in the .deb archive"
        return 1
    fi
    mkdir -p "$srcdir/deb-data"
    tar -xf "$_data_tar" -C "$srcdir/deb-data"
}

package() {
    install -d "$pkgdir/opt/antigravity"

    # The .deb extracts to usr/share/antigravity/
    local _app_dir="$srcdir/deb-data/usr/share/antigravity"
    if [ ! -d "$_app_dir" ]; then
        # Fallback: search for the application directory
        _app_dir=$(find "$srcdir/deb-data" -maxdepth 3 -type d -name "antigravity" | head -n 1)
    fi

    if [ -z "$_app_dir" ] || [ ! -d "$_app_dir" ]; then
        error "Could not find extracted application directory"
        return 1
    fi

    cp -r "$_app_dir"/* "$pkgdir/opt/antigravity/"

    install -d "$pkgdir/usr/bin"

    # Create a bash script wrapper with flag support (similar to Cursor)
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

# Read electron flags
# don't edit the electron binary name here! simply change _electronversion in the PKGBUILD and rebuild :)
name=electron39
electronflags=()
for f in "${XDG_CONFIG_HOME:-$HOME/.config}/${name}-flags.conf" \
         "${XDG_CONFIG_HOME:-$HOME/.config}/electron-flags.conf"; do
    if [[ -f "${f}" ]]; then
        while IFS= read -r line; do
            [[ "${line}" =~ ^[[:space:]]*# ]] && continue
            [[ -z "${line}" ]] && continue
            electronflags+=("${line}")
        done < "${f}"
        break
    fi
done

ELECTRON_RUN_AS_NODE=1 exec /usr/lib/${name}/electron \
    /opt/antigravity/resources/app/out/cli.js \
    "${electronflags[@]}" \
    --app=/opt/antigravity/resources/app \
    "${codeflags[@]}" \
    "$@"
WRAPPER
    chmod +x "$pkgdir/usr/bin/antigravity"

    # Install icon
    install -d "$pkgdir/usr/share/pixmaps"
    _icon_path="$pkgdir/opt/antigravity/resources/app/resources/linux/code.png"
    if [ -f "$_icon_path" ]; then
        ln -s "/opt/antigravity/resources/app/resources/linux/code.png" "$pkgdir/usr/share/pixmaps/antigravity.png"
    else
        echo "Warning: Icon not found at expected path, searching..."
        _found_icon=$(find "$pkgdir/opt/antigravity" -name "*.png" | head -n 1)
        if [ -n "$_found_icon" ]; then
            _rel_path=${_found_icon#$pkgdir}
            ln -s "$_rel_path" "$pkgdir/usr/share/pixmaps/antigravity.png"
        fi
    fi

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
