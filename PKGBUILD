# Maintainer: Mufaro <contact@mufaro.dev>
pkgname=antigravity-bin
pkgver=2.5.5.4923483625488384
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

# Configurable Electron runtime:
# Set _use_system_electron to 'true' to use a system-wide Electron package.
# This avoids installing the heavy bundled Electron binaries (~200MB).
_use_system_electron=false
_electron_pkg="electron30" # The system Electron package/binary to use (e.g. electron, electron30)

# Set dependency conditionally
if [[ "$_use_system_electron" == "true" ]]; then
    depends+=("$_electron_pkg")
fi

_get_latest_pkg_url() {
    local _page_html _ide_url _js
    # Fetch download page HTML
    _page_html=$(curl -sSf --compressed https://antigravity.google/download 2>/dev/null)
    
    # 1. Search directly in download page HTML for linux-x64 Antigravity IDE tarball link (excluding hub)
    _ide_url=$(echo "$_page_html" | grep -o -E 'https?://[^"'\''>]+/linux-x64/[^"'\''>]+\.tar\.gz' | grep -v 'antigravity-hub' | head -n 1)

    # 2. If not found in HTML directly, search referenced JS scripts
    if [[ -z "$_ide_url" ]]; then
        for _js in $(echo "$_page_html" | grep -o -E '(/_astro/|/assets/|/)[a-zA-Z0-9_-]+\.js' | sort -u); do
            [[ "$_js" != http* ]] && _js="https://antigravity.google${_js}"
            _ide_url=$(curl -sSf --compressed "$_js" 2>/dev/null | grep -o -E 'https?://[^"'\''>]+/linux-x64/[^"'\''>]+\.tar\.gz' | grep -v 'antigravity-hub' | head -n 1)
            [[ -n "$_ide_url" ]] && break
        done
    fi

    if [[ -n "$_ide_url" ]]; then
        echo "$_ide_url"
        return 0
    fi

    # Fallback URL if scraping fails
    echo "https://edgedl.me.gvt1.com/edgedl/release2/j0qc3/antigravity/stable/2.5.5-4923483625488384/linux-x64/Antigravity%20IDE.tar.gz"
}

_get_latest_pkg_info() {
    local _url _info
    _url=$(_get_latest_pkg_url)
    _info=$(echo "$_url" | sed -n 's|.*/\([^/]*\)/linux-x64/.*|\1|p')
    if [[ -n "$_info" ]]; then
        echo "$_info"
    else
        echo "2.5.5-4923483625488384"
    fi
}

pkgver() {
    local _info
    _info=$(_get_latest_pkg_info)
    # Convert "2.5.5-4923483625488384" to "2.5.5.4923483625488384"
    echo "${_info//-/.}"
}

prepare() {
    local _tar_url _info _tar_file

    _tar_url=$(_get_latest_pkg_url)
    _info=$(_get_latest_pkg_info)
    _tar_file="${srcdir}/Antigravity.tar.gz"

    msg2 "Downloading latest tarball version: ${_info}"
    msg2 "From URL: ${_tar_url//%/%%}"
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

    if [[ "$_use_system_electron" == "true" ]]; then
        msg2 "Installing resources only (using system $_electron_pkg)..."
        cp -r "$_app_dir/resources" "$pkgdir/opt/antigravity/"
    else
        msg2 "Installing full bundled Electron distribution..."
        cp -r "$_app_dir"/* "$pkgdir/opt/antigravity/"
    fi

    install -d "$pkgdir/usr/bin"

    # Create a bash wrapper script that launches the prebuilt binary or system electron
    cat > "$pkgdir/usr/bin/antigravity" <<WRAPPER
#!/bin/bash

set -euo pipefail

# Read antigravity-specific flags
codeflags=()
_flags_file="\${XDG_CONFIG_HOME:-\$HOME/.config}/antigravity-flags.conf"
if [[ -f "\${_flags_file}" ]]; then
    while IFS= read -r line; do
        [[ "\${line}" =~ ^[[:space:]]*# ]] && continue
        [[ -z "\${line}" ]] && continue
        codeflags+=("\${line}")
    done < "\${_flags_file}"
fi
WRAPPER

    if [[ "$_use_system_electron" == "true" ]]; then
        cat >> "$pkgdir/usr/bin/antigravity" <<WRAPPER

# Launch using system electron
exec "/usr/bin/$_electron_pkg" /opt/antigravity/resources/app/ "\${codeflags[@]}" "\$@"
WRAPPER
    else
        cat >> "$pkgdir/usr/bin/antigravity" <<WRAPPER

# Launch using bundled electron
exec /opt/antigravity/antigravity-ide "\${codeflags[@]}" "\$@"
WRAPPER
    fi

    chmod +x "$pkgdir/usr/bin/antigravity"

    # Install the application icon
    msg2 "Installing application icon..."
    install -Dm644 "$pkgdir/opt/antigravity/resources/app/resources/linux/code.png" "$pkgdir/usr/share/pixmaps/antigravity.png"

    # Install shell completions if present
    if [[ -f "$pkgdir/opt/antigravity/resources/completions/bash/antigravity-ide" ]]; then
        msg2 "Installing bash completions..."
        mkdir -p "$pkgdir/usr/share/bash-completion/completions"
        sed 's/antigravity-ide/antigravity/g' \
            "$pkgdir/opt/antigravity/resources/completions/bash/antigravity-ide" \
            > "$pkgdir/usr/share/bash-completion/completions/antigravity"
        chmod 644 "$pkgdir/usr/share/bash-completion/completions/antigravity"
    fi
    if [[ -f "$pkgdir/opt/antigravity/resources/completions/zsh/_antigravity-ide" ]]; then
        msg2 "Installing zsh completions..."
        mkdir -p "$pkgdir/usr/share/zsh/site-functions"
        sed 's/antigravity-ide/antigravity/g' \
            "$pkgdir/opt/antigravity/resources/completions/zsh/_antigravity-ide" \
            > "$pkgdir/usr/share/zsh/site-functions/_antigravity"
        chmod 644 "$pkgdir/usr/share/zsh/site-functions/_antigravity"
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

