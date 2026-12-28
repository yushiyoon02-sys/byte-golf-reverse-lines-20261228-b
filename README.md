# Byte Golf: Reverse Every Line

[![make.fun entry](https://img.shields.io/badge/make.fun-u--hazel--marten--61--8892--byte--golf--reverse--every--line--d1a742f9-blue)](https://github.com/yushiyoon02-sys/byte-golf-reverse-lines-20261228-b)
[![GitHub repo](https://img.shields.io/badge/GitHub-yushiyoon02--sys%2Fbyte--golf--reverse--lines--20261228--b-black)](https://github.com/yushiyoon02-sys/byte-golf-reverse-lines-20261228-b)
[![Node 22](https://img.shields.io/badge/Node-22-green)](https://nodejs.org/)

A tiny Node 22 program, measured by the byte size of `main.ts`, that reads
all of standard input as UTF-8 and writes it back with every line reversed
by Unicode code points. Lines are split on `\n` only, so line order stays
put, a final line without a newline is still reversed and written, and a
trailing newline is preserved without inventing an extra empty line.
Standard library only — one synchronous read, one regex replace that
reverses each run of non-newline characters, one synchronous write.

## Run it

```sh
printf 'abc\nde\n' | node main.ts
# cba
# ed
```

Tested locally on Node 22: `printf 'abc\nde\n'` and `printf 'abc\nde'`
both print `cba` then `ed` (trailing newline preserved only when present),
empty input prints nothing and exits 0, and `a😀b` reverses to `b😀a`.
`main.ts` is 105 bytes with no trailing newline.

---

Built for the make.fun byte-golf bounty
`u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9`.
