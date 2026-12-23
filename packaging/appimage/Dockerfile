FROM rockylinux:8

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    APPIMAGE_EXTRACT_AND_RUN=1 \
    PATH=/opt/cmake/bin:$PATH

# CPack's AppImage generator requires CMake >= 4.2, newer than Rocky 8 ships.
RUN set -eu; \
    dnf install -y ca-certificates git gzip python39 tar; \
    alternatives --set python3 /usr/bin/python3.9; \
    arch="$(uname -m)"; \
    case "$arch" in \
        x86_64) sha256=5bb505d5e0cca0480a330f7f27ccf52c2b8b5214c5bba97df08899f5ef650c23 ;; \
        aarch64) sha256=e529c75f18f27ba27c52b329efe7b1f98dc32ccc0c6d193c7ab343f888962672 ;; \
        *) echo "Unsupported AppImage architecture: $arch" >&2; exit 1 ;; \
    esac; \
    archive="cmake-4.2.3-linux-${arch}.tar.gz"; \
    cd /tmp; \
    curl -fsSL --retry 3 -O "https://github.com/Kitware/CMake/releases/download/v4.2.3/${archive}"; \
    echo "${sha256}  ${archive}" | sha256sum -c -; \
    mkdir -p /opt/cmake; \
    tar -xzf "$archive" -C /opt/cmake --strip-components=1; \
    rm "$archive"; \
    dnf clean all

# Reuse the Rocky packages, appimagetool and release bundle pins from CI setup.
# Some bundled tools are owner-executable only. Let the host UID run them too.
COPY tools/appimage_buildenv.sh /opt/mixxx/tools/
RUN set -e; \
    BUILDENV_RELEASE=TRUE; \
    BUILDENV_BASEPATH=/opt/mixxx/buildenv; \
    source /opt/mixxx/tools/appimage_buildenv.sh setup; \
    mkdir -p "$BUILDENV_BASEPATH"; \
    cd "$BUILDENV_BASEPATH"; \
    archive="${BUILDENV_NAME}.zip"; \
    curl -fsSL --retry 3 -o "$archive" "$BUILDENV_URL"; \
    echo "${BUILDENV_SHA256}  ${archive}" | sha256sum -c -; \
    cmake -E tar xf "$archive"; \
    rm "$archive"; \
    test -f "${MIXXX_VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"; \
    test -d "$CMAKE_PREFIX_PATH"; \
    chmod -R a+rX "${CMAKE_PREFIX_PATH}/tools"; \
    { \
        echo 'source /opt/rh/gcc-toolset-12/enable || return'; \
        printf 'export %s=%q\n' \
            BUILDENV_NAME "$BUILDENV_NAME" \
            MIXXX_VCPKG_ROOT "$MIXXX_VCPKG_ROOT" \
            VCPKG_TARGET_TRIPLET "$VCPKG_TARGET_TRIPLET" \
            CMAKE_PREFIX_PATH "$CMAKE_PREFIX_PATH"; \
    } > /opt/mixxx/buildenv.sh; \
    printf 'pcm.!default {\n  type null\n}\npcm.sysdefault null\n' > /etc/asound.conf; \
    dnf clean all

ENV CC=/opt/rh/gcc-toolset-12/root/usr/bin/cc \
    CXX=/opt/rh/gcc-toolset-12/root/usr/bin/c++

WORKDIR /workspace
ENTRYPOINT ["/bin/bash", "-c", "source /opt/mixxx/buildenv.sh && exec \"$@\"", "--"]
CMD ["/bin/bash"]
