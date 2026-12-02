# ARC

**ARC: Adaptive Resource Coordination for Write Stall Mitigation in LSM-Tree**, published at IEEE CCGrid 2026. [Paper](https://doi.org/10.1109/CCGrid68966.2026.00063)

ARC tracks flush and compaction pressure separately to mitigate write stalls in LSM-tree key-value stores. It adjusts the memtable size, target SSTable size, and the numbers of background flush and compaction threads at runtime.

## Build

On Ubuntu, install the build tools and gflags, then build `db_bench`.

```bash
sudo apt-get update
sudo apt-get install -y build-essential git libgflags-dev

git clone https://github.com/ErosBryant/ARC.git
cd ARC
make -j10 db_bench
```

The default `db_bench` target uses a debug build. For a release build from a clean checkout, pass `DEBUG_LEVEL=0` to `make`. Platform-specific dependencies and optional compression libraries are listed in [INSTALL.md](INSTALL.md).

## Citation

```bibtex
@inproceedings{zhao2026arc,
  author    = {Guangxun Zhao and Yongjie Zhu and Suhwan Shin and Seehwan Yoo and Jongmoo Choi},
  title     = {{ARC}: Adaptive Resource Coordination for Write Stall Mitigation in {LSM-Tree}},
  booktitle = {2026 IEEE 26th International Symposium on Cluster, Cloud and Internet Computing (CCGrid)},
  year      = {2026},
  pages     = {530--539},
  publisher = {IEEE},
  doi       = {10.1109/CCGrid68966.2026.00063}
}
```
