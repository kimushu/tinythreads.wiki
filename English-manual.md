# TinyThreads wiki (English)

'TinyThreads' is a library which provides multi-threading environment with POSIX thread (_pthread_) compatible APIs for embedded boards with 32-bit microcontrollers. You can easily build a multi-threaded environment under limited ROM/RAM conditions.

* Pros
    * Because it conforms to POSIX thread API, you don't need to learn new API.
    * Because it is designed to be integrated with IDE of each CPU, you can easily apply to your projects.
* Cons
    * The kinds and functions of synchronization object is less than other RTOSs. (It is a constraint to making API to be POSIX compliant)
        * For example, there is no equivalent to _event flags_ which can be handled in interrupt handlers.
