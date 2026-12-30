# Blood 0.0.28 toolchain. Official release tarball, checksum pinned in SHA256SUMS.
# There is no upstream image. This file is the image.
FROM ubuntu:24.04@sha256:541f4bc68ba6724c7bbf055e3f8e9fd1be134f690a5521a22e7904249ed82f09

RUN echo 'APT::Sandbox::User "root";' > /etc/apt/apt.conf.d/no-sandbox \
  && apt-get update \
  && apt-get install -y --no-install-recommends ca-certificates curl clang \
  && rm -rf /var/lib/apt/lists/*

COPY SHA256SUMS /tmp/SHA256SUMS
RUN curl -fsSL -o /tmp/blood-0.0.28-linux-x86_64.tar.gz \
      https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz \
  && cd /tmp && sha256sum -c SHA256SUMS \
  && mkdir -p /opt/blood \
  && tar -xzf /tmp/blood-0.0.28-linux-x86_64.tar.gz -C /opt/blood \
  && rm /tmp/blood-0.0.28-linux-x86_64.tar.gz /tmp/SHA256SUMS \
  && test -x /opt/blood/blood \
  && /opt/blood/blood --version

ENV PATH="/opt/blood:${PATH}"
WORKDIR /src
