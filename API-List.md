# Supported features

Most features are provided in &lt;pthread.h&gt; header file.

## Thread operation and scheduling

| Interface | Name                            | Conforming to | Remarks |
|:----------|:--------------------------------|:--------------|:--------|
| Type      | pthread\_t                      | POSIX.1-2001  | |
| Function  | pthread\_create()               | POSIX.1-2001  | |
| Function  | pthread\_exit()                 | POSIX.1-2001  | |
| Function  | pthread\_join()                 | POSIX.1-2001  | |
| Function  | pthread\_detach()               | POSIX.1-2001  | |
| Function  | pthread\_self()                 | POSIX.1-2001  | |
| Function  | pthread\_equal()                | POSIX.1-2001  | |
| Type      | pthread\_attr\_t                | POSIX.1-2001  | |
| Function  | pthread\_attr\_init()           | POSIX.1-2001  | |
| Function  | pthread\_attr\_destroy()        | POSIX.1-2001  | |
| Function  | pthread\_attr\_setdetachstate() | POSIX.1-2001  | |
| Function  | pthread\_attr\_getdetachstate() | POSIX.1-2001  | |
| Function  | pthread\_attr\_setschedparam()  | POSIX.1-2001  | |
| Function  | pthread\_attr\_getschedparam()  | POSIX.1-2001  | |
| Function  | pthread\_attr\_setschedpolicy() | POSIX.1-2001  | |
| Function  | pthread\_attr\_getschedpolicy() | POSIX.1-2001  | |
| Function  | pthread\_attr\_setstack()       | POSIX.1-2001  | |
| Function  | pthread\_attr\_getstack()       | POSIX.1-2001  | |
| Function  | pthread\_attr\_setstacksize()   | POSIX.1-2001  | |
| Function  | pthread\_attr\_getstacksize()   | POSIX.1-2001  | |
| Function  | sched\_get\_priority\_max()     | POSIX.1-2001  | &lt;sched.h&gt; |
| Function  | sched\_get\_priority\_min()     | POSIX.1-2001  | &lt;sched.h&gt; |
| Function  | shced\_yield()                  | POSIX.1-2001  | &lt;sched.h&gt; |

## Mutex

| Interface | Name                        | Conforming to | Remarks |
|:----------|:----------------------------|:--------------|:--------|
| Type      | pthread\_mutex\_t           | POSIX.1-2001  | |
| Macro     | PTHREAD\_MUTEX\_INITIALIZER | POSIX.1-2001  | |
| Function  | pthread\_mutex\_destroy()   | POSIX.1-2001  | |
| Function  | pthread\_mutex\_init()      | POSIX.1-2001  | |
| Function  | pthread\_mutex\_lock()      | POSIX.1-2001  | |
| Function  | pthread\_mutex\_trylock()   | POSIX.1-2001  | |
| Function  | pthread\_mutex\_unlock()    | POSIX.1-2001  | |

## Semaphore

| Interface | Name           | Conforming to | Remarks |
|:----------|:---------------|:--------------|:--------|
| Type      | sem\_t         | POSIX.1-2001  | &lt;semaphore.h&gt; |
| Function  | sem\_destroy() | POSIX.1-2001  | &lt;semaphore.h&gt; |
| Function  | sem\_init()    | POSIX.1-2001  | &lt;semaphore.h&gt; |
| Function  | sem\_post()    | POSIX.1-2001  | &lt;semaphore.h&gt; Can be used in ISR |
| Function  | sem\_wait()    | POSIX.1-2001  | &lt;semaphore.h&gt; |
| Function  | sem\_trywait() | POSIX.1-2001  | &lt;semaphore.h&gt; |

## Conditional variables

| Interface | Name                       | Conforming to | Remarks |
|:----------|:---------------------------|:--------------|:--------|
| Type      | pthread\_cond\_t           | POSIX.1-2001  | |
| Macro     | PTHREAD\_COND\_INITIALIZER | POSIX.1-2001  | |
| Function  | pthread\_cond\_destroy()   | POSIX.1-2001  | |
| Function  | pthread\_cond\_init()      | POSIX.1-2001  | |
| Function  | pthread\_cond\_broadcast() | POSIX.1-2001  | |
| Function  | pthread\_cond\_signal()    | POSIX.1-2001  | |
| Function  | pthread\_cond\_wait()      | POSIX.1-2001  | |

## Once control

| Interface | Name                | Conforming to | Remarks     |
|:----------|:--------------------|:--------------|:------------|
| Type      | pthread\_once\_t    | POSIX.1-2001  | |
| Macro     | PTHREAD\_ONCE\_INIT | POSIX.1-2001  | |
| Function  | pthread\_once()     | POSIX.1-2001  | |

## Features outside of pthreads

| Interface | Name                | Conforming to | Remarks     |
|:----------|:--------------------|:--------------|:------------|
| Function  | sleep()             | POSIX.1-2001  | &lt;unistd.h&gt; |
| Function  | usleep()            | POSIX.1-2001  | &lt;unistd.h&gt; |

## Non POSIX standard features

| Interface | Name                 | Conforming to | Remarks     |
|:----------|:---------------------|:--------------|:------------|
| Function  | pthread_getname_np() | Nonstandard GNU extension | |
| Function  | pthread_setname_np() | Nonstandard GNU extension | |

# Dropped features

The features below are dropped because they are not useful in "tiny" multi-threading environment.
As a general rule, they have never been supported in the future.

- pthread\_atfork()
- pthread\_cancel()
- pthread\_key\*()
- pthread\_getspecific()
- pthread\_setspecific()
- sem\_open()
- sem\_unlink()
