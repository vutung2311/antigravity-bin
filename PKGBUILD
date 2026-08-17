# Maintainer: Mufaro <contact@mufaro.dev>
pkgname=antigravity-bin
pkgver=2.14.0.5449404535144448
pkgrel=1
pkgdesc="Google Antigravity - Agentic Development Platform (Pre-built Binary)"
arch=('x86_64')
url="https://antigravity.google/"
license=('Proprietary')
depends=('alsa-lib' 'gtk3' 'nss' 'libxss' 'libxtst' 'xdg-utils' 'libsecret')
makedepends=('curl' 'python')
options=('!strip')

source=()
sha256sums=()

# Configurable Electron runtime:
# Set _use_system_electron to 'true' to use a system-wide Electron package.
# This avoids installing the heavy bundled Electron binaries (~200MB).
# Defaults can be overridden via environment variables during makepkg invocation.
: "${_use_system_electron:=true}"
: "${_electron_pkg:=electron42}" # The system Electron package/binary to use (e.g. electron42)

# Set dependency conditionally
if [[ "$_use_system_electron" == "true" ]]; then
    depends+=("$_electron_pkg")
fi

_fetch_url() {
    curl -sSfL --compressed \
        --connect-timeout 10 \
        --max-time 30 \
        --retry 3 \
        --retry-delay 1 \
        -H "User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:130.0) Gecko/20100101 Firefox/130.0" \
        "$@"
}

_get_latest_pkg_url() {
    local _cache_file="${srcdir:-${XDG_CACHE_HOME:-$HOME/.cache}}/.antigravity_url_cache"
    if [[ -s "$_cache_file" ]]; then
        cat "$_cache_file"
        return 0
    fi

    local _api_info="" _page_html="" _hub_url="" _js
    local _fallback_url="https://storage.googleapis.com/antigravity-public/antigravity-hub/2.14.0-5449404535144448/linux-x64/Antigravity.tar.gz"

    # 1. Query canonical Antigravity Hub auto-updater releases API
    _api_info=$(_fetch_url --max-time 8 "https://antigravity-hub-auto-updater-974169037036.us-central1.run.app/releases" 2>/dev/null | \
        grep -o -E '"version":"[^"]+","execution_id":"[^"]+"' | head -n 1 | \
        sed -E 's/"version":"([^"]+)","execution_id":"([^"]+)"/\1-\2/' || true)

    # 2. Fetch download page HTML
    _page_html=$(_fetch_url https://antigravity.google/download 2>/dev/null || true)

    # 3. Search directly in download page HTML for linux-x64 Antigravity Hub tarball link (excluding IDE)
    if [[ -n "$_page_html" ]]; then
        _hub_url=$(echo "$_page_html" | grep -o -E 'https?://[^"'\''>]+/linux-x64/[^"'\''>]+\.tar\.gz' | grep 'antigravity-hub' | head -n 1 || true)
        if [[ -z "$_hub_url" ]]; then
            _hub_url=$(echo "$_page_html" | grep -o -E 'https?://[^"'\''>]+/linux-x64/[^"'\''>]+\.tar\.gz' | grep -v -i 'ide' | head -n 1 || true)
        fi

        # 4. If not found in HTML directly, search referenced JS scripts
        if [[ -z "$_hub_url" ]]; then
            for _js in $(echo "$_page_html" | grep -o -E '(/_astro/|/assets/|/)[a-zA-Z0-9_-]+\.js' | sort -u); do
                [[ "$_js" != http* ]] && _js="https://antigravity.google${_js}"
                _hub_url=$(_fetch_url "$_js" 2>/dev/null | grep -o -E 'https?://[^"'\''>]+/linux-x64/[^"'\''>]+\.tar\.gz' | grep 'antigravity-hub' | head -n 1 || true)
                [[ -z "$_hub_url" ]] && _hub_url=$(_fetch_url "$_js" 2>/dev/null | grep -o -E 'https?://[^"'\''>]+/linux-x64/[^"'\''>]+\.tar\.gz' | grep -v -i 'ide' | head -n 1 || true)
                [[ -n "$_hub_url" ]] && break
            done
        fi
    fi

    # Determine highest version candidate between API and scraped URL
    local _html_info="" _best_info=""
    if [[ -n "$_hub_url" ]]; then
        _html_info=$(echo "$_hub_url" | sed -n 's|.*/\([^/]*\)/linux-x64/.*|\1|p')
    fi

    local _candidates=()
    [[ -n "$_api_info" ]] && _candidates+=("$_api_info")
    [[ -n "$_html_info" ]] && _candidates+=("$_html_info")

    if ((${#_candidates[@]} > 0)); then
        _best_info=$(printf '%s\n' "${_candidates[@]}" | sort -uV | tail -n 1)
    fi

    if [[ -n "$_best_info" ]]; then
        mkdir -p "$(dirname "$_cache_file")" 2>/dev/null || true
        if [[ "$_best_info" == "$_html_info" && -n "$_hub_url" ]]; then
            echo "$_hub_url" > "$_cache_file" 2>/dev/null || true
            echo "$_hub_url"
            return 0
        fi
        local _resolved_url="https://storage.googleapis.com/antigravity-public/antigravity-hub/${_best_info}/linux-x64/Antigravity.tar.gz"
        echo "$_resolved_url" > "$_cache_file" 2>/dev/null || true
        echo "$_resolved_url"
        return 0
    fi

    echo "$_fallback_url"
}

_get_latest_pkg_info() {
    local _url _info
    _url=$(_get_latest_pkg_url)
    _info=$(echo "$_url" | sed -n 's|.*/\([^/]*\)/linux-x64/.*|\1|p')
    if [[ "$_info" =~ ^[0-9]+\.[0-9]+ ]]; then
        echo "$_info"
    else
        echo "2.14.0-5449404535144448"
    fi
}

pkgver() {
    local _info
    _info=$(_get_latest_pkg_info)
    # Convert "2.14.0-5449404535144448" to "2.14.0.5449404535144448"
    echo "${_info//-/.}"
}

prepare() {
    local _tar_url _info _tar_file

    _tar_url=$(_get_latest_pkg_url)
    _info=$(_get_latest_pkg_info)
    _tar_file="${srcdir}/Antigravity-${_info}.tar.gz"

    # Check if archive already exists and is a valid gzip tarball
    if [[ -f "$_tar_file" ]] && tar -tzf "$_tar_file" >/dev/null 2>&1; then
        msg2 "Found existing valid archive: ${_tar_file##*/}, skipping re-download."
    else
        msg2 "Downloading latest tarball version: ${_info}"
        msg2 "From URL: ${_tar_url//%/%%}"
        # Attempt resumable download
        if ! curl -fSL -# \
            --connect-timeout 15 \
            --retry 3 \
            --retry-delay 2 \
            -C - \
            -o "$_tar_file" "$_tar_url"; then
            msg2 "Resume failed or server rejected byte ranges; retrying clean download..."
            rm -f "$_tar_file"
            curl -fSL -# \
                --connect-timeout 15 \
                --retry 3 \
                --retry-delay 2 \
                -o "$_tar_file" "$_tar_url"
        fi
    fi

    # Verify tarball integrity before extraction
    if ! tar -tzf "$_tar_file" >/dev/null 2>&1; then
        error "Downloaded archive is corrupted. Please re-run makepkg."
        rm -f "$_tar_file"
        return 1
    fi

    msg2 "Extracting tarball..."
    rm -rf "$srcdir/extract"
    mkdir -p "$srcdir/extract"
    tar -xf "$_tar_file" -C "$srcdir/extract"
}

package() {
    install -d "$pkgdir/opt/antigravity"

    local _app_dir
    _app_dir=$(find "$srcdir/extract" -mindepth 1 -maxdepth 1 -type d -name "Antigravity*" | head -n 1)
    if [[ -z "$_app_dir" || ! -d "$_app_dir" ]]; then
        _app_dir=$(find "$srcdir/extract" -mindepth 1 -maxdepth 1 -type d | head -n 1)
    fi

    if [ -z "$_app_dir" ] || [ ! -d "$_app_dir" ]; then
        error "Could not find extracted application directory"
        return 1
    fi

    if [[ "$_use_system_electron" == "true" ]]; then
        msg2 "Installing resources only (using system $_electron_pkg)..."
        cp -a "$_app_dir/resources" "$pkgdir/opt/antigravity/"

        # Provide a launcher helper that overrides process.resourcesPath so that
        # bundled components (such as language_server) are correctly resolved under system electron
        cat > "$pkgdir/opt/antigravity/antigravity.js" <<'EOF'
const path = require('path');
const resourcesDir = path.join(__dirname, 'resources');
Object.defineProperty(process, 'resourcesPath', {
    value: resourcesDir,
    configurable: true,
    writable: true
});
require(path.join(resourcesDir, 'app.asar'));
EOF
    else
        msg2 "Installing full bundled Electron distribution..."
        cp -a "$_app_dir"/* "$pkgdir/opt/antigravity/"
    fi

    # Install license files
    msg2 "Installing license files..."
    install -d "$pkgdir/usr/share/licenses/$pkgname"
    for _lic in "$_app_dir"/LICENSE* "$_app_dir"/LICENSES*; do
        if [[ -f "$_lic" ]]; then
            install -Dm644 "$_lic" "$pkgdir/usr/share/licenses/$pkgname/$(basename "$_lic")"
        fi
    done

    # Ensure executable permissions on bundled helper binaries if present
    if [[ -d "$pkgdir/opt/antigravity/resources/bin" ]]; then
        chmod 755 "$pkgdir/opt/antigravity/resources/bin"/* 2>/dev/null || true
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

if ! command -v "$_electron_pkg" >/dev/null 2>&1; then
    echo "Error: $_electron_pkg is not found in PATH." >&2
    echo "Please install it using: pacman -S $_electron_pkg" >&2
    exit 1
fi

# Launch using system electron
if [[ -f /opt/antigravity/antigravity.js ]]; then
    exec "/usr/bin/$_electron_pkg" /opt/antigravity/antigravity.js "\${codeflags[@]}" "\$@"
elif [[ -d /opt/antigravity/resources/app ]]; then
    exec "/usr/bin/$_electron_pkg" /opt/antigravity/resources/app "\${codeflags[@]}" "\$@"
else
    exec "/usr/bin/$_electron_pkg" /opt/antigravity/resources/app.asar "\${codeflags[@]}" "\$@"
fi
WRAPPER
    else
        cat >> "$pkgdir/usr/bin/antigravity" <<WRAPPER

# Launch using bundled electron
if [[ -x /opt/antigravity/antigravity ]]; then
    exec /opt/antigravity/antigravity "\${codeflags[@]}" "\$@"
else
    exec /opt/antigravity/antigravity-ide "\${codeflags[@]}" "\$@"
fi
WRAPPER
    fi

    chmod 755 "$pkgdir/usr/bin/antigravity"

    # Install the application icon
    msg2 "Installing application icon..."
    install -d "$pkgdir/usr/share/pixmaps"
    if [[ -f "$pkgdir/opt/antigravity/resources/app/resources/linux/code.png" ]]; then
        install -Dm644 "$pkgdir/opt/antigravity/resources/app/resources/linux/code.png" "$pkgdir/usr/share/pixmaps/antigravity.png"
    elif [[ -f "$pkgdir/opt/antigravity/resources/app.asar" ]]; then
        python3 -c "
import json, struct
try:
    with open('$pkgdir/opt/antigravity/resources/app.asar', 'rb') as f:
        f.seek(4)
        u2 = struct.unpack('<I', f.read(4))[0]
        f.seek(12)
        u4 = struct.unpack('<I', f.read(4))[0]
        header = json.loads(f.read(u4).decode('utf-8'))
        if 'icon.png' in header.get('files', {}):
            info = header['files']['icon.png']
            f.seek(8 + u2 + int(info['offset']))
            with open('$pkgdir/usr/share/pixmaps/antigravity.png', 'wb') as out:
                out.write(f.read(int(info['size'])))
except Exception:
    pass
" 2>/dev/null || true
    fi

    # Install shell completions if present
    if [[ -f "$pkgdir/opt/antigravity/resources/completions/bash/antigravity" ]]; then
        msg2 "Installing bash completions..."
        mkdir -p "$pkgdir/usr/share/bash-completion/completions"
        install -Dm644 "$pkgdir/opt/antigravity/resources/completions/bash/antigravity" \
            "$pkgdir/usr/share/bash-completion/completions/antigravity"
    elif [[ -f "$pkgdir/opt/antigravity/resources/completions/bash/antigravity-ide" ]]; then
        msg2 "Installing bash completions..."
        mkdir -p "$pkgdir/usr/share/bash-completion/completions"
        sed 's/antigravity-ide/antigravity/g' \
            "$pkgdir/opt/antigravity/resources/completions/bash/antigravity-ide" \
            > "$pkgdir/usr/share/bash-completion/completions/antigravity"
        chmod 644 "$pkgdir/usr/share/bash-completion/completions/antigravity"
    fi
    if [[ -f "$pkgdir/opt/antigravity/resources/completions/zsh/_antigravity" ]]; then
        msg2 "Installing zsh completions..."
        mkdir -p "$pkgdir/usr/share/zsh/site-functions"
        install -Dm644 "$pkgdir/opt/antigravity/resources/completions/zsh/_antigravity" \
            "$pkgdir/usr/share/zsh/site-functions/_antigravity"
    elif [[ -f "$pkgdir/opt/antigravity/resources/completions/zsh/_antigravity-ide" ]]; then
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

