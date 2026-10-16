# Debug image used by me to troubleshooting
# Last update: 2026/10/16

# Stage 1: install and prune everything on top of the Debian base
FROM debian:trixie-slim AS build

RUN apt-get update -y \
    && apt-get install -y --no-install-recommends bash ca-certificates netcat-openbsd curl wget \
	bind9-dnsutils net-tools iproute2 iputils-ping tmux git less openssh-client \
	tcpdump sysstat procps htop nmap-common traceroute util-linux \
	fping mtr-tiny ethtool iptables netplan.io iperf ansible \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /var/cache/apt/* /var/log/* /tmp/* \
	/usr/share/doc/* /usr/share/man/* /usr/share/info/* /usr/share/lintian/* \
    && find /usr/share/locale -mindepth 1 -maxdepth 1 ! -name 'en*' -exec rm -rf {} + \
    && find / -xdev -name '__pycache__' -type d -prune -exec rm -rf {} +
RUN addgroup --system mlt && adduser --system --ingroup mlt mlt

# Stage 2: flatten the result into a single layer
FROM scratch

COPY --from=build / /

ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

USER root

ENTRYPOINT [ "/bin/bash" ]

LABEL org.opencontainers.image.title="debian-slim-debug" \
      org.opencontainers.image.description="A lightweight image to doing troubleshooting in Kubernetes." \
      org.opencontainers.image.authors="Alexandre Mulatinho <alex@livredigital.com>" \
      org.opencontainers.image.version="1.0.1" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.source="https://github.com/mulatinho/sre/debian-slim-debug" \
      org.opencontainers.image.documentation="https://mulatinho.net/posts/debian-slim-debug"
