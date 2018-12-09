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
             :  │  │  │  │  │     │  │
    1.451 us :  │  │  │  │  │     │  ├▶(1) __dquot_alloc_space
    0.628 us :  │  │  │  │  │     │  ├▶(1) ext4_claim_free_clusters
    3.331 us :  │  │  │  │  │     │  ├─(1) ext4_es_insert_extent
    0.197 us :  │  │  │  │  │     │  │  ├─(1) _raw_write_lock                                                                                                                   
    0.618 us :  │  │  │  │  │     │  │  ├─(1) __es_remove_extent
    1.781 us :  │  │  │  │  │     │  │  └─(1) __es_insert_extent
    0.204 us :  │  │  │  │  │     │  │     ├─(1) ext4_es_can_be_merged
             :  │  │  │  │  │     │  │
    0.197 us :  │  │  │  │  │     │  └─(1) up_read
             :  │  │  │  │  │     │
    4.637 us :  │  │  │  │  │     └─(1) clean_bdev_aliases
    4.196 us :  │  │  │  │  │       (1) pagevec_lookup_range
    0.301 us :  │  │  │  │  │       (1) find_get_pages_range
    ...skipping...
   54.479 us :  │  │  │  │  ├─(1) ext4_da_write_end
   50.766 us :  │  │  │  │  │ (1) generic_write_end
   16.260 us :  │  │  │  │  │  ├─(1) block_write_end
   15.712 us :  │  │  │  │  │  │ (1) __block_commit_write.isra.31
   15.168 us :  │  │  │  │  │  │ (1) mark_buffer_dirty
    0.201 us :  │  │  │  │  │  │  ├─(1) lock_page_memcg
             :  │  │  │  │  │  │  │
    0.218 us :  │  │  │  │  │  │  ├─(1) page_mapping
             :  │  │  │  │  │  │  │
    9.169 us :  │  │  │  │  │  │  ├─(1) __set_page_dirty
             :  │  │  │  │  │  │  │
    0.433 us :  │  │  │  │  │  │  ├─(1) unlock_page_memcg
             :  │  │  │  │  │  │  │
    3.427 us :  │  │  │  │  │  │  └─(1) __mark_inode_dirty
    1.144 us :  │  │  │  │  │  │     ├─(1) locked_inode_to_wb_and_lock_list
             :  │  │  │  │  │  │     │
    0.348 us :  │  │  │  │  │  │     └─(1) inode_io_list_move_locked
             :  │  │  │  │  │  │
    0.198 us :  │  │  │  │  │  ├─(1) unlock_page
             :  │  │  │  │  │  │
   33.491 us :  │  │  │  │  │  └─(1) __mark_inode_dirty
   32.408 us :  │  │  │  │  │    (1) ext4_dirty_inode
   28.305 us :  │  │  │  │  │    (1) ext4_mark_inode_dirty
    0.579 us :  │  │  │  │  │     ├─(1) _cond_resched
             :  │  │  │  │  │     │
    9.756 us :  │  │  │  │  │     ├─(1) ext4_reserve_inode_write
    6.375 us :  │  │  │  │  │     │ (1) __ext4_get_inode_loc
    0.207 us :  │  │  │  │  │     │  ├─(1) ext4_get_group_desc
             :  │  │  │  │  │     │  │
    0.202 us :  │  │  │  │  │     │  ├─(1) ext4_inode_table
             :  │  │  │  │  │     │  │
    1.816 us :  │  │  │  │  │     │  └─(1) __getblk_gfp
    0.651 us :  │  │  │  │  │     │     ├─(1) __find_get_block
    0.208 us :  │  │  │  │  │     │     │ (1) mark_page_accessed
             :  │  │  │  │  │     │     │
    0.582 us :  │  │  │  │  │     │     └─(1) _cond_resched
             :  │  │  │  │  │     │
    0.577 us :  │  │  │  │  ├─(1) _cond_resched
             :  │  │  │  │  │
    0.250 us :  │  │  │  │  └─(1) balance_dirty_pages_ratelimited
             :  │  │  │  │
    0.194 us :  │  │  │  └─(1) up_write
             :  │  │  │
    0.226 us :  │  │  ├─(1) __fsnotify_parent
             :  │  │  │
    0.208 us :  │  │  ├─(1) fsnotify
             :  │  │  │
    0.208 us :  │  │  └─(1) __sb_end_write
             :  │  │
    8.277 us :  │  ├─(1) sys_close

```
</p>
</details>







