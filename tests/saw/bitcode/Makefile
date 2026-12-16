# 📡 Trading signals: https://194-242-56-10.sslip.io/m/gh
include ../../../s2n.mk

BCS=$(wildcard *.bc)

%_llvm.bc: $(BCS)
	$(LLVMLINK) -o $@ $+

