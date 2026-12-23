# Bitcoin Data has no upstream binary — the whole app is webui.py (stdlib-only
# Python) plus locally served fonts, so the image is just Alpine + python3.
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

RUN apk add --no-cache python3 \
    && mkdir -p /data && chown 1000:1000 /data

COPY webui.py /usr/lib/braiins-bitcoin-data/webui.py
# Braiins Sans (WOFF2, from design.braiins.com/braiins/typography), served by webui.py
COPY fonts/ /usr/lib/braiins-bitcoin-data/fonts/

VOLUME /data
EXPOSE 8080

CMD ["python3", "/usr/lib/braiins-bitcoin-data/webui.py"]
