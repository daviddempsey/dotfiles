FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd
RUN apt-get update && apt-get install -y --no-install-recommends \
    qemu-system-x86 qemu-utils cloud-image-utils ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY start-vm.sh /usr/local/bin/start-vm
ENTRYPOINT ["/bin/sh", "/usr/local/bin/start-vm"]
