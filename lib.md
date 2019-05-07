# command-line.c

```
// 将argv的地址信息保存到全局变量argv_start和argv_size中, 同时为argv分配新的地址空间, 以便后续proctitle_set可以执行
void ovs_cmdl_proctitle_init(int argc, char **argv)
// 设置ps显示的进程名称, 格式大概为 "program_name: some string ..."
void ovs_cmdl_proctitle_set(const char *format, ...)
// 回复argv的内容
void ovs_cmdl_proctitle_restore(void)
```