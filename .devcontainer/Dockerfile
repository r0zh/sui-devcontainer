FROM oven/bun:latest

RUN apt-get update && \
    apt-get install -y curl

ENV SUIUP_INSTALL_DIR="/usr/local/bin/"

RUN curl -sSfL https://raw.githubusercontent.com/r0zh/suiup/main/install.sh | sh

ENV SUIUP_DEFAULT_BIN_DIR="/usr/local/bin/"
RUN suiup install sui -y
RUN suiup install mvr -y


ENTRYPOINT ["bash"]