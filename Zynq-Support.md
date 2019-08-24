TinyThreads (since v1.5) supports ARM Cortex-A9 on Xilinx Zynq-7000 series. TinyThreads can be integrated with Xilinx SDK.

* Tested on Xilinx Vivado 2018.3

# How to install

1. Confirm location of your Xilinx SDK. For example, `C:\Xilinx\SDK\2018.3` on Windows.
1. Download zip or tarball from [Release page](https://github.com/kimushu/tinythreads/releases) and unpack on `<SDK_location>/data/embeddedsw/ThirdParty/bsp/`
1. If your Xilinx SDK already running, please quit and relaunch.

# How to use
## Applying to new projects

1. When you creates a new _Application Project_ or _Board Support Package Project_, choose *tinythreads* from OS platform list.
![](images/zynq_app_proj.png) ![](images/zynq_bsp_proj.png)
1. Then, you can customize settings in _tinythreads_ group in BSP Settings window.
![](images/zynq_bspsetting.png)

# Settings
|Group|Name|Description|
|--|--|--|
|features|enable\_cond|Enable condition variable APIs (`pthread_cond_*`)|
|features|enable\_mutex|Enable mutex APIs (`pthread_mutex_*`)|
|features|enable\_sem|Enable semaphore APIs (`sem_*`)|
|features|enable\_once|Enable once control APIs (`pthread_once_*`)|
|features|enable\_rwlock|Ignored. Currently reader-writer lock is not supported.|
|features|enable\_spin|Ignored. Currently spinlock is not supported.|
|features|enable\_sleep|Enable sleep APIs (`sleep`, `usleep`)|
|features|enable\_profile|Enable task-switch counting (for debugging)|
|features|enable\_name|Enable thread name APIs (`pthread_{get,set}name_np`) (for debugging)|
|others|min\_stack\_size|Specify default size of stacks in bytes.|
|others|strict\_check|Enable more assertions to detect invalid state|
|others|thread\_safe\_newlib|Enable thread-safe newlib. If disabled, RAM usage will be reduced but some newlib APIs are unsafe in multi-threaded environment.|
|others|enable\_vfp\_switch|Enable VFP context switching|
|scheduling|preemption\_enabled|Enable preemption|
|scheduling|preemption\_interval|Specify interval of preemption in milliseconds|
|scheduling|priority\_max|Specify maximum value of priority (means _lowest_ priority). Valid range is 1 to 255.|
|scheduling|priority\_min|Specify minimum value of priority (means _highest_ priority). Valid range is 1 to 255.|
|scheduling|priority\_default|Specify default priority. Valid range is `priority_min` to `priority_max`.|
|scheduling|policy\_default\_fifo|If enabled, FIFO will be used as the default scheduling policy. If disabled, Round-robin will be used.|

# Caveats
* Instruction mode
    * Only ARM mode supported. Thumb mode is _not_ supported.
* API usage in ISR (interrupt handlers)
    * Only `sem_post()` can be used in ISR.
    * If other APIs are used in ISR, behavior is unpredictable.
* Interrupt usage in your application
    * TinyThreads has an instance of XScuGic internally to use tick interrupts.
    * If you want to access XScuGic, you can get a pointer to XScuGic by `tth_get_xcsugic_instance()` function.
        ```c
        // Example
        #include "bspconfig.h"  /* For tth_get_xscugic_instance */
        #include "xscugic.h"    /* For XScuGic_xxx APIs */
        
        void setup_interrupts()
        {
            XScuGic *InstancePtr = (XScuGic *)tth_get_xscugic_instance();
            XScuGic_Connect(InstancePtr, ...); 
        }
        ```
* Newlib thread safety
    * If you disabled `thread_safe_newlib`, `_impure_ptr` in newlib will not be managed by TinyThreads. In this case, newlib functions may be unsafe when they are called from multiple threads.
* VFP usage in ISR
    * You cannot use VFP (Floating point and Advanced SIMD) in ISR. If they are used, undefined exception occurs.
* VFP usage in threads
    * If `enable_vfp_switch` is enabled, each thread has own VFP registers. (TinyThreads manages VFP context on demand)
        * VFP context switch needs a lot of memory copy and time, so it will be delayed until each thread accesses VFP registers.
    * If `enable_vfp_switch` is disabled, all threads shares VFP registers.
