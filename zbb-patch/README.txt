Export time: 2026-08-09T17:30:25+08:00

BASE_OWRT=/home/lian20/openwrt
ZBB_OWRT=/home/lian20/zbb/openwrt
BASE_KDIR=/home/lian20/openwrt/build_dir/target-riscv64_riscv64_musl/linux-starfive_generic/linux-6.6.119
ZBB_KDIR=/home/lian20/zbb/openwrt/build_dir/target-riscv64_riscv64_musl/linux-starfive_generic/linux-6.6.119

Authoritative patch:
  999-riscv-zbb-bitops-checksum-full-experimental.patch

Best-effort review patches:
  901-riscv-zbb-bitops-best-effort.patch
  902-riscv-checksum-backport-best-effort.patch
  903-riscv-checksum-benchmark-best-effort.patch

Changed files:
  arch/riscv/include/asm/bitops.h
  arch/riscv/include/asm/bitops/zbb.h
  arch/riscv/include/asm/checksum.h
  arch/riscv/lib/Makefile
  arch/riscv/lib/csum.c
  include/asm-generic/checksum.h
  lib/Makefile
  lib/checksum_benchmark.c
  lib/zbb_bitmap_benchmark.c

Key file presence in full patch:
  yes  arch/riscv/include/asm/bitops.h
  yes  arch/riscv/include/asm/bitops/zbb.h
  yes  arch/riscv/include/asm/checksum.h
  yes  arch/riscv/lib/Makefile
  yes  arch/riscv/lib/csum.c
  yes  lib/Makefile
  yes  lib/checksum_benchmark.c
  yes  lib/zbb_bitmap_benchmark.c

Generated/build-artifact exclusion check:
  ok: generated artifact paths are absent

Checksum keyword check:
148:+#define ip_fast_csum ip_fast_csum
156:+__sum16 csum_ipv6_magic(const struct in6_addr *saddr,
172:+static inline __sum16 ip_fast_csum(const void *iph, unsigned int ihl)
213:+				roriw	%[csum], %[csum], 16		\n\
260:+__sum16 csum_ipv6_magic(const struct in6_addr *saddr,
308:+			roriw	%[sum], %[sum], 16			\n\
319:+EXPORT_SYMBOL(csum_ipv6_magic);
426:+			rev8	%[csum], %[csum]		\n\
440:+			roriw	%[fold_temp], %[csum], 16	\n\
444:+			rev8	%[csum], %[csum]		\n\
521:+			roriw	%[fold_temp], %[csum], 16	\n\
630:+static noinline void bench_csum_partial(const char *name,
645:+		sum = csum_partial(buf, len, (__force __wsum)i);
656:+static noinline void bench_ip_fast_csum(struct iphdr *iph, int iters)
668:+		acc += (__force u16)ip_fast_csum((const unsigned char *)iph, iph->ihl);
675:+	checksum_bench_print("ip_fast_csum_ihl5", end - start, iters, acc);
678:+static noinline void bench_csum_ipv6_magic(int iters)
708:+		sum = csum_ipv6_magic(&saddr, &daddr,
718:+	checksum_bench_print("csum_ipv6_magic_tcp_1500", end - start, iters, acc);
750:+	bench_csum_partial("csum_partial_64B_aligned",       buf,     64,   200000);
751:+	bench_csum_partial("csum_partial_64B_misaligned",    buf + 1, 64,   200000);
753:+	bench_csum_partial("csum_partial_256B_aligned",      buf,     256,  100000);
754:+	bench_csum_partial("csum_partial_256B_misaligned",   buf + 1, 256,  100000);
756:+	bench_csum_partial("csum_partial_1500B_aligned",     buf,     1500, 50000);
757:+	bench_csum_partial("csum_partial_1500B_misaligned",  buf + 1, 1500, 50000);
759:+	bench_csum_partial("csum_partial_4096B_aligned",     buf,     4096, 20000);
760:+	bench_csum_partial("csum_partial_4096B_misaligned",  buf + 1, 4096, 20000);
762:+	bench_ip_fast_csum(iph, 500000);
763:+	bench_csum_ipv6_magic(500000);

Existing patch files found under optimized OpenWrt tree were listed in:
  found-existing-patches.txt
and copied, if possible, into:
  source-patches/

IMPORTANT:
  Use the combined 999 patch for actual OpenWrt application.
  The 901/902/903 split patches are best-effort review aids and may overlap in Makefile hunks.
  Do not place both the combined patch and split review patches in patches-6.6 simultaneously.
