```
# Append a FDT to a zImage and adjust the length header field so that OFW
# loads the full file into memory

flen() { printf "%08x" $(cat $* |wc -c) |sed 's/\(..\)\(..\)\(..\)\(..\)/\4\3 \2\1/'; }

BEFORE=$(flen arch/arm/boot/zImage)
AFTER=$(flen arch/arm/boot/zImage arch/arm/boot/dts/mmp2-olpc-xo-1-75.dtb)

cat arch/arm/boot/zImage arch/arm/boot/dts/mmp2-olpc-xo-1-75.dtb |xxd |
        sed "s/^\(00000020: .... .... .... .... .... ....\) $BEFORE/\1 $AFTER/" |
        xxd -r >arch/arm/boot/zImage-olpc
```
