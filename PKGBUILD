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

# Configurable Electron runtime:
# Set _use_system_electron to 'true' to use a system-wide Electron package.
# This avoids installing the heavy bundled Electron binaries (~200MB).
_use_system_electron=false
_electron_pkg="electron30" # The system Electron package/binary to use (e.g. electron, electron30)

# Set dependency conditionally
if [[ "$_use_system_electron" == "true" ]]; then
    depends+=("$_electron_pkg")
fi

_get_latest_pkg_info() {
    local _js_file _ide_url
    # Fetch the download page and find the main JS bundle
    _js_file=$(curl -sSf --compressed https://antigravity.google/download | grep -o -E 'main-[a-zA-Z0-9]+\.js' | head -n 1)
    if [[ -n "$_js_file" ]]; then
        # Fetch the main JS bundle and find the latest linux-x64 Antigravity IDE tarball link
        _ide_url=$(curl -sSf --compressed "https://antigravity.google/${_js_file}" | grep -o -E 'https?://[a-zA-Z0-9.-]+/edgedl/release2/j0qc3/antigravity/stable/[0-9.-]+/linux-x64/Antigravity%20IDE\.tar\.gz' | head -n 1)
        if [[ -n "$_ide_url" ]]; then
            # Extract the version and build id (e.g., 2.0.1-4861014005645312)
            echo "${_ide_url}" | sed -n 's|.*/stable/\([^/]*\)/linux-x64/.*|\1|p'
            return 0
        fi
    fi
    # Fallback to hardcoded version if scraping fails
    echo "2.0.1-4861014005645312"
}

pkgver() {
    local _info
    _info=$(_get_latest_pkg_info)
    # Convert "2.0.1-4861014005645312" to "2.0.1.4861014005645312"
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

