# Blood

<div align="center">
  <img src="https://blood-lang.org/card.png" alt="Blood" />
</div>

## isi

- [basic code](/blood/basic/README.md)

## tentang Blood

nama : Blood<br/>
sejak : 2026<br/>
dibuat oleh : [Anomaly](https://github.com/anomalyco)<br/>
tujuan pembuatan : bahasa pemrograman serbaguna yang cepat, memory-safe tanpa garbage collector, dengan typed effects dan verifikasi bawaan.<br/>
status : early pre-alpha, sintaks masih sering berubah<br/>
situs web resmi : [blood-lang.org](https://blood-lang.org/)<br/>
learning : [guide](https://github.com/anomalyco/blood/tree/dev/docs/guide), [examples](https://github.com/anomalyco/blood/tree/dev/skills/blood/examples)

## install

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## run script

```bash
cd blood/basic

# cek kode
blood check

# jalankan semua test
blood test

# jalankan satu pelajaran
blood run basic.hello_world.main
```

## belajar dari terminal

```bash
blood guide
blood guide list
blood guide language
blood guide std
```
