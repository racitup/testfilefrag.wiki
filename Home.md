##Welcome to the testfilefrag wiki!
Below are tables of results for each script version. Please contact me if you have any testing results or feedback.

##How to tell if your version of filefrag will work?
1. Run `man filefrag`
2. Scroll down to the bottom
3. If it displays `1.43-WIP` and a date after 2012, it should work

####Results v1.1.0
Environment | vfat | ext4 | hfsplus | ntfs | xfs | btrfs | Notes
------------|------|------|---------|------|-----|-------|------
Ubuntu trusty kernels v3.16.0 & v4.1.20 with e2fsprogs **v1.42.9** | **FAIL** | N/A | N/A | N/A | N/A | N/A | Known issue with filefrag [here](http://git.kernel.org/cgit/fs/ext2/e2fsprogs.git/commit/?id=01824c9bbcd2c1037085213f6cd7d591f78db9c5) first fixed in v1.42.12
Ubuntu trusty kernels v3.16.0 & v4.1.20 with e2fsprogs **v1.42.12** (from vivid) | **FAIL** | PASS | PASS | PASS | PASS | ERROR | btrfs mkfs causes exception with: `Error: error checking /dev/loop3p1 mount status`, returncode=1
Ubuntu trusty kernels v3.16.0 & v4.1.20 & v4.4.0 with e2fsprogs **v1.43-WIP** (15Mar2016) | PASS | PASS | PASS | PASS | PASS | ERROR | Possibly fixed by [this commit](https://github.com/tytso/e2fsprogs/commit/f008143cf5bfb93b5f5a0cb7018091b6f38301f8)
Ubuntu trusty & e2fsprogs **v1.42.13** | **FAIL** | PASS | PASS | PASS | PASS | ERROR |
Ubuntu trusty & e2fsprogs tag **v1.43** (v1.42.13 17May2015) | **FAIL** | PASS | PASS | PASS | PASS | ERROR |
Ubuntu trusty & e2fsprogs **v1.43-WIP-2012-09-22** | N/A | N/A | N/A | N/A | N/A | N/A | filefrag API different
Ubuntu trusty & e2fsprogs **v1.43-WIP-2015-05-18** | PASS | PASS | PASS | PASS | PASS | ERROR | Possibly fixed by [this commit](https://github.com/tytso/e2fsprogs/commit/f008143cf5bfb93b5f5a0cb7018091b6f38301f8)
