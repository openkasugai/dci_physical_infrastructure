FROM docker.io/golang:1.26.10-trixie

WORKDIR /usr/src/network_module

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-venv \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /venv

ENV VIRTUAL_ENV=/venv
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

RUN python3 -m pip install --upgrade pip
RUN pip3 install ansible
RUN ansible --version

COPY network/internal/server/implementation/ansible.cfg /root/.ansible.cfg

COPY common /usr/src/common

COPY network/go.mod network/go.sum ./
RUN go mod download

COPY network/api api/
COPY network/cmd cmd/
COPY network/factory factory/
COPY network/internal internal/

RUN go build -o network_module cmd/server/main.go

CMD ["./network_module"]
