Assembly - Hello World

```bash
# 1
as hello.s -o hello.o
```

```bash
# 2. linker
gcc -o hello hello.o -nostdlib -static
```

```bash
# 3. run
./hello
```
