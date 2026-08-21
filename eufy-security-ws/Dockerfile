ARG BUILD_FROM
FROM $BUILD_FROM

ARG EUFY_SECURITY_WS_VERSION
# Pinned commit on atheismann/eufy-security-client, branched from the
# eufy-security-client@4.1.0 tag (the exact version eufy-security-ws pins),
# adding the DevicePanAndTilt/DeviceCalibrate/preset commands that are
# missing for SoloCam E30 (T8171) upstream. See
# https://github.com/bropat/eufy-security-client/pull/721 (unmerged) for
# the equivalent change under review upstream.
ARG EUFY_SECURITY_CLIENT_PATCH_REF=fead2aa6ef4f0217ee5d63b6b20dfd8d810be92c

WORKDIR /usr/src/app
RUN \
    set -x \
    # The Alpine 3.23 base image (see build.yaml) ships Node.js 24 in its main
    # repository, so nodejs/npm install directly with no edge-repo workarounds.
    && apk add --no-cache \
        jq \
        nodejs \
        npm \
        git \
    && node --version \
    # Fail the build if the base ever regresses below Node 24.
    && case "$(node --version)" in v24.*) ;; *) echo "Expected Node 24, got $(node --version)" >&2; exit 1 ;; esac \
    && printf '%s\n' \
        '{' \
        '  "name": "eufy-security-ws-addon",' \
        '  "private": true,' \
        '  "dependencies": {' \
        "    \"eufy-security-ws\": \"${EUFY_SECURITY_WS_VERSION}\"" \
        '  },' \
        '  "overrides": {' \
        "    \"eufy-security-client\": \"git+https://github.com/atheismann/eufy-security-client.git#${EUFY_SECURITY_CLIENT_PATCH_REF}\"" \
        '  }' \
        '}' \
        > package.json \
    && npm install --force

COPY run.sh /
RUN chmod a+x /run.sh
WORKDIR /data

CMD [ "/run.sh" ]