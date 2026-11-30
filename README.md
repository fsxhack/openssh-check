
#!/bin/bash

echo "===== OPENSSH CVE-2026-123158 CHECK ====="

SSHD=$(command -v sshd)

if [ -z "$SSHD" ]; then
    echo "ERRO: sshd não encontrado."
    exit 1
fi

VER=$("$SSHD" -V 2>&1 | head -1)
echo "OpenSSH: $VER"

if ldd --version 2>&1 | grep -qi musl || \
   find /lib /usr/lib -name 'ld-musl-*.so.1' 2>/dev/null | grep -q .; then
    MUSL=yes
else
    MUSL=no
fi

CONF=$("$SSHD" -T 2>/dev/null)

PAM=$(echo "$CONF" | awk '$1=="usepam"{print $2}')
PASS=$(echo "$CONF" | awk '$1=="passwordauthentication"{print $2}')

SHADOW=$(awk -F: '
$2=="*" {star=1}
$2 ~ /^\$[56]\$/ {hash=1}
END {if(star && hash) print "yes"; else print "no"}
' /etc/shadow 2>/dev/null)

echo "musl libc: $MUSL"
echo "PAM: ${PAM:-indisponível}"
echo "PasswordAuthentication: ${PASS:-indisponível}"
echo "Condições de contas: ${SHADOW:-indisponível}"

if [[ "$MUSL" == yes && "$PAM" == no && \
      "$PASS" == yes && "$SHADOW" == yes ]]; then
    echo "RESULTADO: EXPOSIÇÃO POTENCIAL - verificar patch do fabricante"
else
    echo "RESULTADO: CONDIÇÕES DE EXPLORAÇÃO NÃO CONFIRMADAS"
fi
