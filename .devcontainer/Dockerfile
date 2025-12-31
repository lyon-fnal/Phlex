FROM almalinux:9
    
    # Install dependencies
    RUN dnf install -y \
        git \
        wget \
        vim \
        unzip \
        tar \
        gzip \
        ca-certificates \
        gcc \
        make \
        openssl-devel \
        bzip2-devel \
        libffi-devel \
        zlib-devel \
        xz-devel \
        readline-devel \
        sqlite-devel \
        bzip2 \
        gcc-toolset-14 \
        && dnf groupinstall -y "Development Tools" \
        && dnf clean all
    