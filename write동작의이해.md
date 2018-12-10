## open + write 과정

### 작업 환경
 > - kernel version: 4.20.0-rc5 
 > - commit ID: 8214bdf7d3e6
 > - git repository: https://kernel.googlesource.com/pub/scm/linux/kernel/git/torvalds/linux.git

### 테스트 소스
```
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

void main()
{
	FILE *fp = fopen("/home/kosslab/hello.txt", "w");

	if (fp) {
		fprintf(fp, "hello linux filesystem\n");
		fclose(fp);
		sync();
	}
}
```