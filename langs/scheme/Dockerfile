FROM alpine:3.21 AS builder

RUN apk add --no-cache build-base curl

ENV VER=10.1.0

RUN curl -L https://github.com/cisco/ChezScheme/releases/download/v$VER/csv$VER.tar.gz \
  | tar xz --strip-components 1

RUN ./configure      \
    --disable-curses \
    --disable-x11    \
 && make -j`nproc`   \
 && make install

RUN strip /usr/bin/scheme

FROM codegolf/lang-base AS amd64

COPY --from=0 /lib/ld-musl-x86_64.so.1 /lib/
COPY --from=0 /boot/ta6le/petite.boot  \
              /boot/ta6le/scheme.boot  /boot/ta6le/

FROM codegolf/lang-base AS arm64

COPY --from=0 /lib/ld-musl-aarch64.so.1 /lib/
COPY --from=0 /boot/tarm64le/petite.boot  \
              /boot/tarm64le/scheme.boot  /boot/tarm64le/

ARG TARGETARCH

FROM ${TARGETARCH}

COPY --from=0 /bin/cat /bin/sh         /bin/
COPY --from=0 /boot/pb/petite.boot     \
              /boot/pb/scheme.boot     /boot/pb/
COPY --from=0 /usr/bin/scheme          /usr/bin/

COPY /schemewrapper /usr/bin/

ENTRYPOINT ["schemewrapper"]

CMD ["--version"]
