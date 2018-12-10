## Open코드 흐름 분석


<details><summary>stuff 1</summary><p>
```bash
  707.558 us : (1) echo-sync
  504.836 us :  ├─(1) fopen
  503.065 us :  │ (1) sys_openat
* 502.658 us :  │ (1) **do_sys_open**
    4.364 us :  │  ├▶(1) getname
    1.369 us :  │  ├▶(1) get_unused_fd_flags
* 493.796 us :  │  ├─(1) **do_filp_open**
  301.223 us :  │  │  ├─(1) **path_openat**
    4.098 us :  │  │  │  ├▶(1) alloc_empty_file       // fetch empty file??
*   0.801 us :  │  │  │  ├▶(1) **path_init**          // nd->path, inode (upper dir)
             :  │  │  │  │
*   8.984 us :  │  │  │  ├▶(1) link_path_walk.part.43
             :  │  │  │  │
  284.630 us :  │  │  │  ├▶(1) do_last
             :  │  │  │  │
    1.676 us :  │  │  │  └▶(1) terminate_walk
    0.210 us :  │  │  └─(1) restore_nameidata
    0.199 us :  │  ├─(1) __fsnotify_parent
    0.201 us :  │  ├─(1) fsnotify
*   0.628 us :  │  ├▶(1) **fd_install**
    0.598 us :  │  └▶(1) putname
             :  │
   14.361 us :  ├─(1) fwrite
```


<details><summary>stuff 2</summary><p>

```bash
    1.676 us :  │  │  │  └▶(1) terminate_walk
```

</p></details>
abc
</p></details>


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
*  26.516 us :  │  │  │  ├▶(1) ext4_lookup           ///inode 탐색이 아닐까?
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

VFS Objects

- super block
파일 시스템 관련
각각의 마운트된 파일시스템은 superblock 객체를 갖는다
- inode (디스크상에서 상주, 메모리 로드)
특정 파일 관련
모든 파일은 디스크상의 inode 레코드로 표현된다
일부는 커널 메모리에 inode 객체로 로드된다
- dentry (커널 메모리에만) - inode 포인터 가지고 있음. parent, child 등 모두 
디렉토리 트리 구조 관련
디렉토리 안의 각각의 엔트리는 dentry로 표현된다
파일경로-inode를 매핑하는 목적
- file 
프로세스가 소유하는 열린 파일 관련 => 실제 dentry 파일을 가리킴 
각각의 task은 파일 핸들에 의해 열린 파일을 추적

VFS memory
kmem_cache_alloc() -slab 할당. dentry, inode 같은거


##### (1) do_sys_oepn (dfd, char *filename, flag, mode)

1. [filename] *tmp = getname(filename)
//ref count 등등 위해

2. get_unused_fd_flags

3. [file] *f = **do_filp_open**(dfd, tmp, &op)

4. fsnotify_open 열렸다고 알려줌. (inode에게 열렸다고 알려주는듯) ??
5. **fd_install**
6. putname


##### (2) do_filp_open (dfd, filename *path, op)
// struct [nameidata] nd;

1. set_nameidata(nd, dfd, filename *name)
현재 dfd, 파일 기준 새 namei 만들어서 current에 달아둠.
2. [file] *filp = **path_openat**(nd, op, flags); //nd로부터 채워올 file 그릇

3. restore_nameidata();
아까 set했던거 빼기


##### (3) path_openat (nd, op, flags)

1. [file] *file = alloc_empty_file(op->open_flag, current_cred());
// find unused file structure and return p*

2. [char] *s = path_init(nd, flags);
// 경로 탐색 nd에 path, inode 등 채워줌. 절대경로 일시도 set_root(nd)

3-1. **link_path_walk**(s, nd)
// 실제 이름 확인하는 함수. 받은 스트링 경로 이름을 탐색(walk)해서 최종 (final) dentry로 바꿈
// 성공시 0과 nd 안에 덴트리와 mnt를 넣어 돌려줌.

dentry cache : current -> fs -> root, pwd

nd->last = 덴트리 여기에 넣는다는건지 ???? (nd->path.dentry가 유력해보임)
last는 path 의 가장 마지막 컴포넌트 저장 (LAST NORM, ROOT, DOT, BIND)
https://www.halolinux.us/kernel-reference/parent-pathname-lookup.html

심볼릭 링크 or 존재하는지 확인할때(walk_component) => lookup_fast, lookup_slow 

3-2. **do_last**

* d_lookup
* d_alloc_parallel
  security_inode_create
* ext4_lookup
* ext4_create
* dput
* vfs_open

3-3. terminate_walk



namei -> 경로 이름 조회 (pathname lookup) 매커니즘

[nameidata] nd->name (filename)
nd->dfd 부모 디렉토리의 file descriptor 번호가 아닐지?
[filename] filename->name (char *name)
[file]  file.f_path = path
[path]  
[inode] 
[current] current->fs (fs_struct -> [path]root,pwd -> [dentry])

dcache - directory-entry (= dentry)의 cache
dentry는 기본적으로 디렉터리 내의 요소들, 즉 파일 (및 하위 디렉터리의) 이름을 나타내는 것이고
(이름 외의 파일에 대한 정보는 inode 상에 저장된다. 물론 dentry에는 주어진 이름을 통해
해당하는 inode를 알아낼 수 있도록 inode 번호를 함께 저장한다.)

dcache는 부모 dentry와 파일 이름을 키로 하는 hash table로 구현되어 있으며
시스템의 가용 메모리 크기에 따라 동적으로 크기를 조정하기 위해 LRU 리스트를 별도로 유지한다.


##### (3) path_openat (nd, op, flags) ???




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
    0.218 us :  │  │  │  │  │  │  ├─(1) page_mapping
    9.169 us :  │  │  │  │  │  │  ├─(1) __set_page_dirty
    0.433 us :  │  │  │  │  │  │  ├─(1) unlock_page_memcg
    3.427 us :  │  │  │  │  │  │  └─(1) __mark_inode_dirty
    1.144 us :  │  │  │  │  │  │     ├─(1) locked_inode_to_wb_and_lock_list
    0.348 us :  │  │  │  │  │  │     └─(1) inode_io_list_move_locked
             :  │  │  │  │  │  │
    0.198 us :  │  │  │  │  │  ├─(1) unlock_page
   33.491 us :  │  │  │  │  │  └─(1) __mark_inode_dirty
   32.408 us :  │  │  │  │  │    (1) ext4_dirty_inode
   28.305 us :  │  │  │  │  │    (1) ext4_mark_inode_dirty
    0.579 us :  │  │  │  │  │     ├─(1) _cond_resched
    9.756 us :  │  │  │  │  │     ├─(1) ext4_reserve_inode_write
    6.375 us :  │  │  │  │  │     │ (1) __ext4_get_inode_loc
    0.207 us :  │  │  │  │  │     │  ├─(1) ext4_get_group_desc
    0.202 us :  │  │  │  │  │     │  ├─(1) ext4_inode_table
    1.816 us :  │  │  │  │  │     │  └─(1) __getblk_gfp
   17.074 us :  │  │  │  │  │     └─(1) ext4_mark_iloc_dirty
    0.577 us :  │  │  │  │  ├─(1) _cond_resched
    0.250 us :  │  │  │  │  └─(1) balance_dirty_pages_ratelimited
    0.194 us :  │  │  │  └─(1) up_write
    0.226 us :  │  │  ├─(1) __fsnotify_parent
    0.208 us :  │  │  ├─(1) fsnotify
    0.208 us :  │  │  └─(1) __sb_end_write
    8.277 us :  │  ├─(1) sys_close
```