Welcome to the blog wiki!

```bash
  707.558 us : (1) echo-sync
  504.836 us :  ├─(1) fopen
  503.065 us :  │ (1) sys_openat
  502.658 us :  │ (1) do_sys_open                                                      
    4.364 us :  │  ├▶(1) getname
    1.369 us :  │  ├▶(1) get_unused_fd_flags
  493.796 us :  │  ├─(1) do_filp_open
  492.973 us :  │  │  ├─(1) path_openat
    6.020 us :  │  │  │  ├▶(1) get_empty_filp
    0.242 us :  │  │  │  ├─(1) path_init
    2.610 us :  │  │  │  ├▶(1) link_path_walk
    1.704 us :  │  │  │  ├▶(1) complete_walk
    2.037 us :  │  │  │  ├▶(1) mnt_want_write
    0.936 us :  │  │  │  ├▶(1) down_write
    0.796 us :  │  │  │  ├▶(1) d_lookup
    5.020 us :  │  │  │  ├▶(1) d_alloc_parallel
    5.496 us :  │  │  │  ├▶(1) security_path_mknod
    0.892 us :  │  │  │  ├▶(1) from_kuid
    0.863 us :  │  │  │  ├▶(1) from_kgid
    7.731 us :  │  │  │  ├▶(1) inode_permission
    0.206 us :  │  │  │  ├─(1) security_inode_create
   26.516 us :  │  │  │  ├▶(1) ext4_lookup
  394.199 us :  │  │  │  ├▶(1) ext4_create
    0.205 us :  │  │  │  ├─(1) fsnotify
    0.196 us :  │  │  │  ├─(1) up_write
    1.330 us :  │  │  │  ├▶(1) dput
    2.158 us :  │  │  │  ├▶(1) may_open
   20.193 us :  │  │  │  ├▶(1) vfs_open
    0.306 us :  │  │  │  ├─(1) open_check_o_direct
    1.046 us :  │  │  │  ├▶(1) ima_file_check
    0.837 us :  │  │  │  ├▶(1) mnt_drop_write
    2.482 us :  │  │  │  └▶(1) terminate_walk
    0.210 us :  │  │  └─(1) restore_nameidata
    0.199 us :  │  ├─(1) __fsnotify_parent
    0.201 us :  │  ├─(1) fsnotify
    0.628 us :  │  ├▶(1) fd_install                                                    
    0.598 us :  │  └▶(1) putname
             :  │
   14.361 us :  ├─(1) fwrite

```