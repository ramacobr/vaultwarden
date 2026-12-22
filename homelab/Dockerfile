# Vaultwarden oficial (variante Alpine, com bem menos pacotes que a Debian)
# e pacotes atualizados. Usa o mesmo volume /data da variante Debian.
FROM ghcr.io/dani-garcia/vaultwarden:1.37.5-alpine
# Versões mínimas que corrigem CVEs: o build falha se alguma não vier.
RUN apk upgrade --no-cache \
 && apk info -e 'busybox>=1.37.0-r35' \
 && apk info -e 'ssl_client>=1.37.0-r35'
