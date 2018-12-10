## Open코드 흐름 분석

```bash
  707.558 us : (1) echo-sync
  504.836 us :  ├─(1) fopen
  503.065 us :  │ (1) sys_openat
* 502.658 us :  │ (1) **do_sys_open**
    4.364 us :  │  ├▶(1) getname                        // [str] -> [filename] filename
    1.369 us :  │  ├▶(1) get_unused_fd_flags
* 493.796 us :  │  ├─(1) **do_filp_open**
  301.223 us :  │  │  ├─(1) **path_openat**             // nameidata 기반 file 객체 만듬. 
    4.098 us :  │  │  │  ├▶(1) alloc_empty_file         // fetch empty file??
*   0.801 us :  │  │  │  ├▶(1) **path_init**            // nd->path, inode (upper dir)
*   8.984 us :  │  │  │  ├▶(1) **link_path_walk**       // string full path -> create dentry ???
    2.976 us :  │  │  │  │  └─(2) walk_component        // 실제 이름 확인하는 함수. 스트링 경로 탐색(walk)해서 최종 (final) dentry로 바꿈
    2.358 us :  │  │  │  │   ▶(2) lookup_fast  
             :  │  │  │  │
  284.630 us :  │  │  │  ├▶(1) do_last
    ...skipping...
  147.128 us :  │  │  │  │  ├─(1) lookup_open           // lookup, (create or open) last
    0.662 us :  │  │  │  │  │  ├▶(1) d_lookup           // check dentry exists
    3.106 us :  │  │  │  │  │  ├▶(1) d_alloc_parallel   // create dentry (new file)
    ...skipping...
    9.982 us :  │  │  │  │  │  ├─(1) ext4_lookup        // check if dentry exists in disk
    6.786 us :  │  │  │  │  │  │  ├▶(1) ext4_find_entry // 디렉토리 dentry (inode)에서 파일 찾기
    ...skipping...
  121.602 us :  │  │  │  │  │  ├─(1) ext4_create        // 없으니 inode를 만들기
    ...skipping...
   72.978 us :  │  │  │  │  │  │  ├─(1) __ext4_new_inode
    6.501 us :  │  │  │  │  │  │  │  ├▶(1) new_inode
    ...skipping...
    0.562 us :  │  │  │  │  │  │  │  ├─(3) ext4_free_inodes_count
    4.411 us :  │  │  │  │  │  │  │  ├▶(1) ext4_read_inode_bitmap
    ...skipping...
    0.142 us :  │  │  │  │  │  │  │  ├─(1) ext4_free_inodes_set
    ...skipping...
   18.391 us :  │  │  │  │  │  │  │  ├▶(1) ext4_ext_tree_init
   11.884 us :  │  │  │  │  │  │  │  ├▶(1) ext4_mark_inode_dirty
    ...skipping...
    0.154 us :  │  │  │  │  │  │  ├─(1) ext4_set_aops
   44.588 us :  │  │  │  │  │  │  ├▶(1) ext4_add_nondir         ???
    ...skipping...
    0.152 us :  │  │  │  │  │  └─(1) fsnotify
    ...skipping...
    0.779 us :  │  │  │  │  ├▶(1) dput
    1.791 us :  │  │  │  │  ├▶(1) may_open
    9.394 us :  │  │  │  │  ├─(1) vfs_open                      // path, file 객체 open
    9.092 us :  │  │  │  │  │ (1) do_dentry_open
    0.463 us :  │  │  │  │  │  ├▶(1) path_get
    ...skipping...
    3.583 us :  │  │  │  │  │  ├─(1) ext4_file_open             ???
    ...skipping...
    1.676 us :  │  │  │  └▶(1) terminate_walk
    0.210 us :  │  │  └─(1) restore_nameidata
    0.199 us :  │  ├─(1) __fsnotify_parent
    0.201 us :  │  ├─(1) fsnotify                               ???
*   0.628 us :  │  ├▶(1) **fd_install**                         ???
    0.598 us :  │  └▶(1) putname
             :  │
   14.361 us :  ├─(1) fwrite
```

VFS Objects

- super block (파일 시스템 관련)  
- inode (특정 파일 관련-디스크상에서 상주, 메모리 로드)  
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

2. [char] *s = **path_init**(nd, flags);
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

== **lookup_open** (빠져 있음!!!)

* d_lookup - 덴트리가 존재하는지 확인 (있으면 ref 카운트 증가)
* d_alloc_parallel - 없으니 새로 만들어줌. (새 파일이니까 만들어줘야함)

  -> may_o_create -> security_inode_create
no_open:
* -> ext4_lookup (새 덴트리지만, 이 파일이 디스크에 있을수도 있음! 디렉토리 inode에서 dentry(파일)을 찾아보자)
* struct buffer_head *bh = ext4_find_entry(dir, &dentry->d_name, &de, NULL);
* 찾아서 있으면 d_splice_alias

* -> ext4_create (못찾았으니까 inode를 만들자!) - 덴트리->inode 포인터, superblock에도 추가.. 등등 
>> ??? Mark Inode Dirty  등 하는 일은 엄청 많음 (inode에 어떤 내용을 추가할지?

* dput - 다썼으니까 ref count 감소

* **vfs_open** ???

3-3. terminate_walk

namei -> 경로 이름 조회 (pathname lookup) 매커니즘  

[nameidata] nd->[filename]name  
            nd->[int]dfd (parent dir - file descriptor)  
[filename] filename->[char]name  
[file]  file.[path]f_path  
        file->[inode]f_inode  
[path]  path->dentry  
[dentry] dentry->inode  
[inode]   
[current] current->[fs_struct]fs  
[fs_struct] fs->[path]root,pwd  
  
dcache - directory-entry (= dentry)의 cache
dentry는 기본적으로 디렉터리 내의 요소들, 즉 파일 (및 하위 디렉터리의) 이름을 나타내는 것이고
(이름 외의 파일에 대한 정보는 inode 상에 저장된다. 물론 dentry에는 주어진 이름을 통해
해당하는 inode를 알아낼 수 있도록 inode 번호를 함께 저장한다.)

dcache는 부모 dentry와 파일 이름을 키로 하는 hash table로 구현되어 있으며
시스템의 가용 메모리 크기에 따라 동적으로 크기를 조정하기 위해 LRU 리스트를 별도로 유지한다.
