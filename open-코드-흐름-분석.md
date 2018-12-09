## Open코드 흐름 분석

<details><summary> fopen 소스코드 보기</summary>
<p>

```bash
  707.558 us : (1) echo-sync
  504.836 us :  ├─(1) fopen
  503.065 us :  │ (1) sys_openat
* 502.658 us :  │ (1) do_sys_open                                                      
    4.364 us :  │  ├▶(1) getname
    1.369 us :  │  ├▶(1) get_unused_fd_flags
* 493.796 us :  │  ├─(1) do_filp_open
  492.973 us :  │  │  ├─(1) path_openat
    6.020 us :  │  │  │  ├▶(1) get_empty_filp
*   0.242 us :  │  │  │  ├─(1) path_init
    ...skipping...
*   0.796 us :  │  │  │  ├▶(1) d_lookup
*   5.020 us :  │  │  │  ├▶(1) d_alloc_parallel
    ...skipping...
    7.731 us :  │  │  │  ├▶(1) inode_permission
    0.206 us :  │  │  │  ├─(1) security_inode_create
*  26.516 us :  │  │  │  ├▶(1) ext4_lookup
* 394.199 us :  │  │  │  ├▶(1) ext4_create
    0.205 us :  │  │  │  ├─(1) fsnotify
    0.196 us :  │  │  │  ├─(1) up_write
*   1.330 us :  │  │  │  ├▶(1) dput
    2.158 us :  │  │  │  ├▶(1) may_open
*  20.193 us :  │  │  │  ├▶(1) vfs_open
    ...skipping...
    2.482 us :  │  │  │  └▶(1) terminate_walk
    0.210 us :  │  │  └─(1) restore_nameidata
    0.199 us :  │  ├─(1) __fsnotify_parent
    0.201 us :  │  ├─(1) fsnotify
*   0.628 us :  │  ├▶(1) fd_install                                                    
    0.598 us :  │  └▶(1) putname
             :  │
   14.361 us :  ├─(1) fwrite
```
</p>
</details>



<details><summary> fopen 소스코드 보기</summary>
<p>

```bash
  707.558 us : (1) echo-sync
  504.836 us :  ├▶(1) fopen
   14.361 us :  ├▶(1) fwrite
  188.361 us :  ├─(1) fclose
  156.639 us :  │  ├─(1) sys_write                                                                                                                                              
  155.420 us :  │  │ (1) vfs_write
    1.193 us :  │  │  ├─(1) __sb_start_write
  145.258 us :  │  │  ├─(1) __vfs_write
  144.846 us :  │  │  │ (1) new_sync_write
  144.387 us :  │  │  │ (1) ext4_file_write_iter
  142.691 us :  │  │  │  ├─(1) __generic_file_write_iter
  131.426 us :  │  │  │  │ (1) generic_perform_write
   74.852 us :  │  │  │  │  ├─(1) ext4_da_write_begin
    0.211 us :  │  │  │  │  │  ├─(1) ext4_nonda_switch
             :  │  │  │  │  │  │
   26.425 us :  │  │  │  │  │  ├─(1) grab_cache_page_write_begin
   25.206 us :  │  │  │  │  │  │  ├─(1) pagecache_get_page
    0.226 us :  │  │  │  │  │  │  │  ├─(1) find_get_entry
             :  │  │  │  │  │  │  │  │
   13.822 us :  │  │  │  │  │  │  │  ├─(1) __page_cache_alloc
   13.418 us :  │  │  │  │  │  │  │  │ (1) alloc_pages_current
    8.012 us :  │  │  │  │  │  │  │  │ (1) __alloc_pages_nodemask
             :  │  │  │  │  │  │  │  │
   10.206 us :  │  │  │  │  │  │  │  └─(1) add_to_page_cache_lru
    ...skipping...
   39.932 us :  │  │  │  │  │  └─(1) ext4_block_write_begin                                                                                                                     
    8.467 us :  │  │  │  │  │     ├─(1) create_empty_buffers
    7.205 us :  │  │  │  │  │     │ (1) alloc_page_buffers
    6.651 us :  │  │  │  │  │     │ (1) alloc_buffer_head
             :  │  │  │  │  │     │
   25.395 us :  │  │  │  │  │     ├─(1) ext4_da_get_block_prep
    1.014 us :  │  │  │  │  │     │  ├─(1) ext4_es_lookup_extent
    1.588 us :  │  │  │  │  │     │  ├─(1) down_read
   14.767 us :  │  │  │  │  │     │  ├─(1) ext4_ext_map_blocks
    2.624 us :  │  │  │  │  │     │  │  ├─(1) ext4_find_extent
             :  │  │  │  │  │     │  │  │
    9.895 us :  │  │  │  │  │     │  │  ├─(1) ext4_ext_put_gap_in_cache
    0.972 us :  │  │  │  │  │     │  │  │  ├─(1) ext4_es_find_delayed_extent_range
             :  │  │  │  │  │     │  │  │  │
    8.263 us :  │  │  │  │  │     │  │  │  └─(1) ext4_es_insert_extent
             :  │  │  │  │  │     │  │  │
    0.282 us :  │  │  │  │  │     │  │  ├─(1) ext4_ext_drop_refs
             :  │  │  │  │  │     │  │  │
```
</p>
</details>







