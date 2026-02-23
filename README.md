## Learning about the tech that makes docker possible
### namespaces
- Built around the utitliy unshare. There is a helpful man page with a sample code written in c for testing namespaces

``` bash
gcc namespaces/user_namespaces.c -o userns_child_exec
./userns_child_exec -p -m -U -M '0 1000 1' -G '0 1000 1' bash; ```
```

## let's try to debug  

gcc -g -Wall namespaces/user_namespaces.c -o userns_child_exec
install clang 
install dap stuff :LazyExtras

ctrl + d + b 
