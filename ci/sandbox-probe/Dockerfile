# Builds sandbox-probe (see main.go); export the binary with docker build -o.

FROM golang:1.27.4@sha256:5f1b98fa02fe396ebce2a0227a0e08309e11792915b9dd2e1f71053d7e7e6666 AS build
WORKDIR /src
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /sandbox-probe

FROM scratch
COPY --from=build /sandbox-probe /sandbox-probe
