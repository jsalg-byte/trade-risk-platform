# --- Stage 1: Builder ---
FROM ubuntu:24.04 AS builder

ENV DEBIAN_FRONTEND=noninteractive \
    VCPKG_ROOT=/opt/vcpkg \
    VCPKG_FORCE_SYSTEM_BINARIES=1

# Install compiler, CMake, Ninja, and vcpkg host prerequisites
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    cmake \
    curl \
    git \
    ninja-build \
    pkg-config \
    tar \
    unzip \
    zip \
    && rm -rf /var/lib/apt/lists/*

# Clone and bootstrap vcpkg
RUN git clone --depth 1 https://github.com/microsoft/vcpkg.git ${VCPKG_ROOT} \
    && ${VCPKG_ROOT}/bootstrap-vcpkg.sh -disableMetrics

WORKDIR /app

# Copy manifest first to cache dependency installation separately from source edits
COPY vcpkg.json ./
# Uncomment the line below if you add a vcpkg-configuration.json baseline file:
# COPY vcpkg-configuration.json ./

# Pre-install manifest dependencies using BuildKit cache mount
RUN --mount=type=cache,target=/root/.cache/vcpkg \
    ${VCPKG_ROOT}/vcpkg install

# Copy build files and C++ source
COPY CMakeLists.txt ./
COPY include/ ./include/
COPY src/ ./src/

# Configure and compile in Release mode
RUN cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake \
    && cmake --build build

# --- Stage 2: Slim Runtime ---
FROM ubuntu:24.04 AS runtime

ENV DEBIAN_FRONTEND=noninteractive

# Install minimal runtime dependencies (add libssl3 later when enabling TLS WebSockets)
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*

# Run as a non-root user
RUN useradd --create-home --shell /bin/bash appuser
USER appuser

WORKDIR /app

# Copy only the compiled binary from the builder stage
# (Update 'quant_engine' if your CMakeLists.txt executable target has a different name)
COPY --from=builder /app/build/quant_engine ./quant_engine

ENTRYPOINT ["./quant_engine"]

