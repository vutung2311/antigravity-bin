# Maintainer: Mufaro <contact@mufaro.dev>
# Local rolling PKGBUILD: resolves the latest published Antigravity (Hub)
# build at parse time so makepkg never rewrites this file.
# Pin a specific build with:
#   ANTIGRAVITY_VERSION=2.39.0 makepkg -si
#   ANTIGRAVITY_VERSION=2.39.0-6460267027103744 makepkg -si
#   ANTIGRAVITY_OFFLINE=1 makepkg -si  (reuse last cached release when offline)

pkgname=antigravity-bin

_hub_base="https://storage.googleapis.com/antigravity-public/antigravity-hub"
_manifest_url="https://antigravity-hub-auto-updater-974169037036.us-central1.run.app/manifest/latest-x64-linux.yml"
_releases_api="https://antigravity-hub-auto-updater-974169037036.us-central1.run.app/releases"
_download_url="https://antigravity.google/download"
_offline_cache="${XDG_CACHE_HOME:-$HOME/.cache}/antigravity-bin/latest"

_fetch_url() {
    curl -sSfL --proto '=https' --proto-redir '=https' \
        --connect-timeout 5 \
        --max-time 15 \
        --retry 2 \
        --retry-delay 1 \
        -H "User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:130.0) Gecko/20100101 Firefox/130.0" \
        "$@"
}

_hub_url_for() {
    echo "${_hub_base}/$1/linux-x64/Antigravity.tar.gz"
}

_is_official_tar_url() {
    [[ "$1" =~ ^https://storage\.googleapis\.com/antigravity-public/antigravity-hub/[0-9]+(\.[0-9]+)*-[0-9]+/linux-x64/Antigravity\.tar\.gz$ ]]
}

# HEAD-check an official GCS tarball URL without following HTTP redirects
_head_official_url() {
    _is_official_tar_url "$1" || return 1
    curl -sSf --proto '=https' \
        --connect-timeout 5 \
        --max-time 15 \
        --retry 2 \
        --retry-delay 1 \
        --head "$1"
}

_get_remote_size() {
    _head_official_url "$1" 2>/dev/null |
        awk 'BEGIN { IGNORECASE=1 } /^content-length:[[:space:]]*[0-9]+/ { gsub(/\r/, ""); print $2; exit }'
}

# Print "<version>-<execution_id> <url>" candidates, newest semver first (ties broken by source priority)
_list_release_candidates() {
    local _idx=0 _info _url
    {
        # 1. Canonical Antigravity Hub auto-updater Electron manifest
        _info=$(_fetch_url --compressed "$_manifest_url" 2>/dev/null |
            grep -o -E 'antigravity-hub/[0-9]+(\.[0-9]+)*-[0-9]+/linux-x64/' |
            head -n 1 |
            sed -E 's|antigravity-hub/([^/]+)/.*|\1|' || true)
        if [[ -n "$_info" ]]; then
            _idx=$((_idx + 1))
            printf '%s %d %s %s\n' "${_info%%-*}" "$_idx" "$_info" "$(_hub_url_for "$_info")"
        fi

        # 2. Direct Hub tarball links on the download page (excludes "Antigravity IDE")
        while IFS= read -r _url; do
            [[ -z "$_url" ]] && continue
            _info=$(printf '%s\n' "$_url" |
                sed -nE 's|.*/([0-9]+(\.[0-9]+)*-[0-9]+)/linux-x64/Antigravity\.tar\.gz$|\1|p')
            if [[ -n "$_info" ]]; then
                _idx=$((_idx + 1))
                printf '%s %d %s %s\n' "${_info%%-*}" "$_idx" "$_info" "$_url"
            fi
        done < <(
            _fetch_url --compressed "$_download_url" 2>/dev/null |
                grep -o -E 'https://storage\.googleapis\.com/antigravity-public/antigravity-hub/[0-9]+(\.[0-9]+)*-[0-9]+/linux-x64/Antigravity\.tar\.gz' |
                awk '!seen[$0]++' || true
        )

        # 3. Canonical Antigravity Hub auto-updater releases JSON API
        while IFS= read -r _info; do
            [[ -z "$_info" ]] && continue
            _idx=$((_idx + 1))
            printf '%s %d %s %s\n' "${_info%%-*}" "$_idx" "$_info" "$(_hub_url_for "$_info")"
        done < <(
            _fetch_url --compressed "$_releases_api" 2>/dev/null |
                awk -v RS='}' '
                    {
                        ver=""; eid=""
                        if (match($0, /"version"[[:space:]]*:[[:space:]]*"([^"]+)"/, v)) ver=v[1]
                        if (match($0, /"execution_id"[[:space:]]*:[[:space:]]*"([^"]+)"/, e)) eid=e[1]
                        if (ver ~ /^[0-9]+(\.[0-9]+)*$/ && eid ~ /^[0-9]+$/) print ver "-" eid
                    }
                ' || true
        )
    } | LC_ALL=C sort -k1,1Vr -k2,2n | awk '!seen[$3, $4]++ { print $3 " " $4 }'
}

# makepkg sources this file more than once per build (including re-exec under fakeroot).
# Export the resolved build once per invocation so all passes agree without re-querying.
_resolve_release() {
    local _pin="${ANTIGRAVITY_VERSION:-}"
    local _offline="${ANTIGRAVITY_OFFLINE:-0}"
    if [[ -n "${_ANTIGRAVITY_RESOLVED:-}" &&
          "${_ANTIGRAVITY_RESOLVED_PIN:-}" == "$_pin" &&
          "${_ANTIGRAVITY_RESOLVED_OFFLINE:-}" == "$_offline" ]]; then
        return 0
    fi

    local _info="" _url="" _cand_info _cand_url
    if [[ -n "$_pin" ]]; then
        if [[ "$_pin" =~ ^[0-9]+(\.[0-9]+)*-[0-9]+$ ]]; then
            _info="$_pin"
            _url=$(_hub_url_for "$_info")
        elif [[ "$_pin" =~ ^([0-9]+(\.[0-9]+)+)\.([0-9]{10,})$ ]]; then
            _info="${BASH_REMATCH[1]}-${BASH_REMATCH[3]}"
            _url=$(_hub_url_for "$_info")
        elif [[ "$_pin" =~ ^[0-9]+(\.[0-9]+)+$ ]]; then
            while read -r _cand_info _cand_url; do
                if [[ "$_cand_info" == "${_pin}-"* ]] && _head_official_url "$_cand_url" >/dev/null 2>&1; then
                    _info="$_cand_info"
                    _url="$_cand_url"
                    break
                fi
            done < <(_list_release_candidates)
        fi
    else
        while read -r _cand_info _cand_url; do
            if _head_official_url "$_cand_url" >/dev/null 2>&1; then
                _info="$_cand_info"
                _url="$_cand_url"
                mkdir -p "${_offline_cache%/*}" 2>/dev/null &&
                    printf '%s %s\n' "$_info" "$_url" > "$_offline_cache" 2>/dev/null || true
                break
            fi
        done < <(_list_release_candidates)

        if [[ -z "$_info" && "$_offline" == "1" && -s "$_offline_cache" ]]; then
            read -r _cand_info _cand_url < "$_offline_cache" || true
            if [[ "$_cand_info" =~ ^[0-9]+(\.[0-9]+)*-[0-9]+$ ]] && _is_official_tar_url "$_cand_url"; then
                echo "==> WARNING: Could not reach upstream; reusing cached Antigravity release ${_cand_info}." >&2
                _info="$_cand_info"
                _url="$_cand_url"
            fi
        fi
    fi

    if [[ -n "$_info" && -n "$_url" ]]; then
        export _ANTIGRAVITY_RESOLVED="${_info} ${_url}"
        export _ANTIGRAVITY_RESOLVED_PIN="$_pin"
        export _ANTIGRAVITY_RESOLVED_OFFLINE="$_offline"
    else
        unset _ANTIGRAVITY_RESOLVED _ANTIGRAVITY_RESOLVED_PIN _ANTIGRAVITY_RESOLVED_OFFLINE
    fi
}

_resolve_release
read -r _release_info _tar_url <<<"${_ANTIGRAVITY_RESOLVED:-}" || true
pkgver="${_release_info//-/.}"
pkgver="${pkgver:?could not resolve the latest Antigravity release; set ANTIGRAVITY_OFFLINE=1 to reuse cache or ANTIGRAVITY_VERSION=<ver>-<execution_id>}"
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
: "${_electron_pkg:=electron41}" # The system Electron package/binary to use (e.g. electron41)

# Set dependency conditionally
if [[ "$_use_system_electron" == "true" ]]; then
    depends+=("$_electron_pkg")
fi

prepare() {
    if ! _is_official_tar_url "$_tar_url"; then
        error "Refusing to download from non-official URL: ${_tar_url}"
        return 1
    fi

    local _tar_file="${srcdir}/Antigravity-${_release_info}.tar.gz"
    local _expected_size
    _expected_size=$(_get_remote_size "$_tar_url" || true)

    # Drop legacy cache file and tarballs left over from previous versions
    rm -f "$srcdir/.antigravity_url_cache"
    find "$srcdir" -maxdepth 1 -name 'Antigravity-*.tar.gz' ! -name "${_tar_file##*/}" -delete

    # Check if archive already exists, matches remote size (when known), and is a valid gzip tarball
    if [[ -f "$_tar_file" ]] &&
       { [[ -z "$_expected_size" ]] || [[ "$(stat -c '%s' "$_tar_file")" == "$_expected_size" ]]; } &&
       tar -tzf "$_tar_file" >/dev/null 2>&1; then
        msg2 "Found existing valid archive: ${_tar_file##*/}, skipping re-download."
    else
        msg2 "Downloading latest tarball version: ${_release_info}"
        msg2 "From URL: ${_tar_url//%/%%}"
        # Attempt resumable HTTPS download without following cross-host redirects
        if ! curl -fS -# \
            --proto '=https' \
            --connect-timeout 15 \
            --retry 3 \
            --retry-delay 2 \
            -C - \
            -o "$_tar_file" "$_tar_url"; then
            msg2 "Resume failed or server rejected byte ranges; retrying clean download..."
            rm -f "$_tar_file"
            curl -fS -# \
                --proto '=https' \
                --connect-timeout 15 \
                --retry 3 \
                --retry-delay 2 \
                -o "$_tar_file" "$_tar_url"
        fi
    fi

    # Verify downloaded byte count against GCS Content-Length when available
    if [[ -n "$_expected_size" && "$(stat -c '%s' "$_tar_file")" != "$_expected_size" ]]; then
        error "Size mismatch for ${_tar_file##*/} (expected ${_expected_size} bytes, got $(stat -c '%s' "$_tar_file"))."
        rm -f "$_tar_file"
        return 1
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

        ln -sf /usr/bin/antigravity "$pkgdir/opt/antigravity/antigravity"

        # Provide a launcher helper that sets identity and paths under system electron
        cat > "$pkgdir/opt/antigravity/antigravity.js" <<'EOF'
const { app } = require('electron');
const path = require('path');
const fs = require('fs');

const name = 'Antigravity';
const resourcesDir = path.join(__dirname, 'resources');
const appPath = path.join(resourcesDir, 'app.asar');

// Change command name in /proc/self/comm
try {
  const fd = fs.openSync('/proc/self/comm', fs.constants.O_WRONLY);
  fs.writeSync(fd, 'antigravity');
  fs.closeSync(fd);
} catch {}

// Remove antigravity.js from process.argv so process.argv[0] remains the executable
const entryIdx = process.argv.findIndex((arg) => arg.endsWith('/antigravity.js') || arg === 'antigravity.js');
if (entryIdx > 0) {
  process.argv.splice(entryIdx, 1);
}

// Set application paths and identity
app.setAppPath(appPath);
app.setName(name);
app.setDesktopName('antigravity.desktop');
app.setPath('userData', path.join(app.getPath('appData'), name));
app.setPath('userCache', path.join(app.getPath('cache'), name));

try {
  const packageJson = JSON.parse(fs.readFileSync(path.join(appPath, 'package.json'), 'utf8'));
  if (packageJson.version) {
    app.setVersion(packageJson.version);
  }
} catch {}

Object.defineProperty(process, 'resourcesPath', {
  value: resourcesDir,
  configurable: true,
  writable: true,
});

require(appPath);
EOF
    else
        msg2 "Installing full bundled Electron distribution..."
        cp -a "$_app_dir"/* "$pkgdir/opt/antigravity/"
    fi

    # Compatibility symlinks for tools expecting standard Debian or FHS paths
    install -d "$pkgdir/usr/share"
    ln -sf /opt/antigravity "$pkgdir/usr/share/antigravity"
    install -d "$pkgdir/opt/antigravity/bin"
    ln -sf /usr/bin/antigravity "$pkgdir/opt/antigravity/bin/antigravity"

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
        [[ "\${line}" =~ ^[[:space:]]*$ ]] && continue
        codeflags+=("\${line}")
    done < "\${_flags_file}"
fi

_cleanup_antigravity_processes() {
    local my_pid="\$\$"
    # Find all root PIDs belonging to Antigravity:
    # 1. language_server and webm_encoder
    # 2. chrome_crashpad_handler configured for Antigravity
    # 3. Antigravity Electron/utility processes (matching /opt/antigravity or user-data-dir)
    # Note: explicitly exclude Antigravity IDE processes to prevent colliding with the IDE
    local roots
    roots=\$(pgrep -u "\$UID" -f "electron.*[ /]opt/antigravity(/| )|/opt/antigravity/(bin/)?antigravity|/opt/antigravity/resources/bin/language_server|/opt/antigravity/resources/bin/webm_encoder|chrome_crashpad_handler.*[aA]ntigravity|--user-data-dir=.*[aA]ntigravity" 2>/dev/null | grep -vw "\$my_pid" || true)
    if [[ -n "\$roots" ]]; then
        roots=\$(ps -o pid=,args= -p \$roots 2>/dev/null | grep -v -E "antigravity-ide|Antigravity IDE" | awk '{print \$1}' || true)
    fi

    if [[ -n "\$roots" ]]; then
        # Recursively collect all descendant processes (e.g. child workers, language servers, spawned daemons)
        local pids
        pids=\$(ps -eo pid,ppid 2>/dev/null | awk -v r="\$roots" '
            BEGIN {
                split(r, root_arr, " ")
                for (i in root_arr) roots[root_arr[i]] = 1
            }
            NR > 1 {
                parent[\$1] = \$2
                children[\$2] = children[\$2] " " \$1
            }
            function walk(p,    arr, i) {
                split(children[p], arr, " ")
                for (i in arr) {
                    if (arr[i] != "" && !(arr[i] in visited)) {
                        visited[arr[i]] = 1
                        print arr[i]
                        walk(arr[i])
                    }
                }
            }
            END {
                for (root in roots) {
                    if (!(root in visited)) {
                        visited[root] = 1
                        print root
                        walk(root)
                    }
                }
            }
        ' 2>/dev/null | grep -vw "\$my_pid" || true)

        if [[ -n "\$pids" ]]; then
            # Double check none of the collected pids belong to Antigravity IDE
            local safe_pids
            safe_pids=\$(ps -o pid=,args= -p \$pids 2>/dev/null | grep -v -E "antigravity-ide|Antigravity IDE" | awk '{print \$1}' || true)
            if [[ -n "\$safe_pids" ]]; then
                # Send SIGTERM first for graceful process termination
                kill -TERM \$safe_pids 2>/dev/null || true

                # Wait up to 2.5s for graceful process termination
                local deadline=\$((SECONDS + 3))
                while (( SECONDS < deadline )); do
                    local any_alive=false
                    for p in \$safe_pids; do
                        if kill -0 "\$p" 2>/dev/null; then
                            any_alive=true
                            break
                        fi
                    done
                    [[ "\$any_alive" == "false" ]] && break
                    sleep 0.2
                done

                # Force terminate any remaining stubborn processes
                local stubborn=""
                for p in \$safe_pids; do
                    if kill -0 "\$p" 2>/dev/null; then
                        stubborn+="\$p "
                    fi
                done
                if [[ -n "\$stubborn" ]]; then
                    kill -KILL \$stubborn 2>/dev/null || true
                fi
            fi
        fi
    fi

    # Clean up stale lockfiles
    local config_dir="\${XDG_CONFIG_HOME:-\$HOME/.config}/Antigravity"
    rm -f "\$config_dir/SingletonLock" "\$config_dir/SingletonCookie" "\$config_dir/SingletonSocket" 2>/dev/null || true
}

_is_main_gui_running() {
    local lock_file="\${XDG_CONFIG_HOME:-\$HOME/.config}/Antigravity/SingletonLock"
    if [[ -L "\$lock_file" || -f "\$lock_file" ]]; then
        local target pid
        target=\$(readlink "\$lock_file" 2>/dev/null || true)
        pid="\${target##*-}"
        if [[ -n "\$pid" && "\$pid" =~ ^[0-9]+$ ]] && kill -0 "\$pid" 2>/dev/null; then
            if [[ -f "/proc/\$pid/cmdline" ]] && tr '\0' ' ' < "/proc/\$pid/cmdline" | grep -v -E "antigravity-ide|Antigravity IDE" | grep -q -E "Antigravity|/opt/antigravity"; then
                return 0
            fi
        fi
    fi
    # Check if main Electron window process is still active (excluding zygotes, utilities, extensions, subshells, and IDE)
    local my_pid="\$\$"
    if pgrep -u "\$UID" -f "electron.*[ /]opt/antigravity(/| )|/opt/antigravity/antigravity" -a 2>/dev/null | grep -v -E "antigravity-ide|Antigravity IDE" | grep -v -- "--type=" | grep -vw "\$my_pid" | grep -q .; then
        return 0
    fi
    return 1
}

# Handle explicit CLI shutdown/cleanup commands
for arg in "\$@"; do
    case "\$arg" in
        --shutdown|--kill|--clean-exit)
            echo "Terminating all Antigravity processes and background daemons..."
            _cleanup_antigravity_processes
            echo "All Antigravity background processes terminated."
            exit 0
            ;;
    esac
done

_is_cli_only=false
for arg in "\$@"; do
    case "\$arg" in
        -h|--help|-v|--version)
            _is_cli_only=true
            break
            ;;
    esac
done

_was_running=false
if _is_main_gui_running; then
    _was_running=true
fi

# Spawn detached background lifecycle supervisor if this is a new GUI session
if [[ "\$_was_running" == "false" && "\$_is_cli_only" == "false" ]]; then
    (
        trap "" HUP
        # Wait up to 10s for the primary window/process to appear
        for _ in {1..50}; do
            _is_main_gui_running && break
            sleep 0.2
        done
        # If the GUI started, monitor it until all windows close
        if _is_main_gui_running; then
            while _is_main_gui_running; do
                sleep 2
            done
            # Wait grace period after windows close to allow normal shutdown
            sleep 2
            # Re-verify that no new GUI instance was opened during the grace period
            if ! _is_main_gui_running; then
                _cleanup_antigravity_processes
            fi
        fi
    ) </dev/null >/dev/null 2>&1 &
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

