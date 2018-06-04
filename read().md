在read()函数里，有Linux给出的定义

NAME
       read - read from a file descriptor

       #include <unistd.h>

       ssize_t read(int fd, void *buf, size_t count);


     fd：文件描述符，用来指向要操作的文件的文件结构体

    buf：一块内存空间

    count：希望读取的字节数

    返回值表示实际读到的字节数（字符串结束符 '\0'不算）

   错误用法：

  fd=open("./test.txt",O_RWONLY)//以只读的方式打开文件 test.txt

   char *buf；

   int n；

   count=1024；

   n=read(fd,buf,count)  ;

这里这种写法是错误的，因为buf现在是在栈里的一个变量，并没有开辟真正的空间，如果此时讲buf输出，buf存放的是一个垃圾值，并没有指向有效的内存的空间，

在使用数组指针的时候要先动态的给数组指针分配空间，

所以，上面的代码对于buf的改动可以有两种形式

1./在堆中先给buf开辟空间，使buf指向一块有效的内存空间 

            buf=malloc(count*sizeof(char));//这里是buf指向一块大小为count的空间

2. 重新定义，在定义的时候，就给buf开辟好内存空间，这里注意，buf中实际可以存放1023个字节，'\0'结束位占掉一个字节

           buf  char buf[1024]; 

再使用read()

   n=read(fd,buf,count)  ;

就没有问题了