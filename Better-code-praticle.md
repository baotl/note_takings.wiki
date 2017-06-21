# @ Define error printing function:
    #define handle_error(msg) \
        do { perror(msg); exit(EXIT_FAILURE); } while (0)

# @ Correct way to handle errno ( number of last error ):
## 1: wrong way to show errno code
The common mistake is to do

    if (some_call() == -1) {
        printf("some_call() failed\n");
        if (errno == ...) { ... }
    }

where errno no longer needs to have the value it had upon return from some_call() (i.e., it may have been changed by printf).

The correct is saving errno value

    if (some_call() == -1) {
        int errsv = errno;
        printf("some_call() failed\n");
        if (errsv == ...) { ... }
    }
     
## 2: declaring errno manually: 
It was common in traditional C to declare errno manually (i.e., extern int errno) instead of including <errno.h>. **DO NOT DO THIS**. It will not work with modern versions of C library. However, on very old UNIX systems, there may be no <errno.h> and the declaration is needed.