# Kernel

Kernel functions pertaining to HMM can be found [migrate_device.c](https://github.com/torvalds/linux/blob/master/mm/migrate_device.c). The [patch](https://patchwork.kernel.org/project/linux-mm/cover/20250306044239.3874247-1-balbirs@nvidia.com/#:~:text=This%20patch%20series%20adds%20support%20for%20THP,added%20in%20vma_migration%20to%20select%20and%20mark) I am using is from [mm-everything-2025-03-04-05-51](https://web.git.kernel.org/pub/scm/linux/kernel/git/akpm/mm.git/tag/?h=mm-everything-2025-03-04-05-51). This patch implements folios via THP. A quick search for MIGRATE_PFN_COMPOUND in [RFC,04/11] will show you how this is implemented. [RFC,11/11] may also be useful when porting the driver to use compound pages. We expect this transition from singular pages to compound pages to improve performance during the kernel runtime. 

Some key functions are migrate_vma_setup, migrate_vma_pages, and migrate_vma_finalize. These functions are called directly by the driver in order to orchestrate a migration. 

Migrate_vma_setup calls migrate_vma_collect_pmd which contains a questionable amount of TLB flushes. I have a custom kernel that reduces these TLB flushes and seems to work without blowing everything up. In the case of a anonExclusive page (which seems to be almost everytime) the pte is cleared and flushed. This is done to refresh the TLB after the pte has been cleared. Then we adjust the flags of our pte in order to set it up as a migration pte. Then we flush the pte again in order to refresh the TLB. This results in every pte being flushed twice in a small period of time. I was able to eliminate the first flush (by replacing it with ptep_get_and_clear) which improves runtime. This seems to be safe to do because we hold a lock over the folio and pte. I think this double flush originated from the developer attempting to unmap and set a migration pte in one walk. It seems they wrote the code for the mapping and then wrote code for the migration pte setting right below it, keeping both flushes (which are probably unncessary).

The custom kernel is located on cci9xvlwp3lws:/build. In this directory I have a file INSTALL.md that shows steps for installing a compiled linux deb. I tend to dpkg -i all deb files created, though I am not sure if that is necessary. You may need to be in person in order to select the kernel in bios, though it does load the last deb that was updated to grub. Just check 'uname -r' after boot. This kernel also needs a custom NVIDIA driver, I have ported this and it is located in ~/hmm-eval/drivers/. Unfortunately that directory is a mess but you will find it. All that is needed is for you to 'sudo insmod <NVIDIA.ko files>', you can check this with 'lsmod' or 'dmesg'. 

# Driver

Our work starts when the UVM Driver batches faults together to be processed. Since managed memory and HMM do without explicit memory management, the driver has to work things out from here. When we get a fault we can start to manage it.

The majority of our driver work is in [uvm_hmm.c](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/kernel-open/nvidia-uvm/uvm_hmm.c). The driver can be build by navigating to the kernel-open dir and using 'make', then we can 'sudo rmmod nvidia-uvm' and 'sudo insmod nvidia-uvm' any errors will show in 'dmesg' and it is important to triple check your work before running an application because it is really easy to crash when adjusting driver code.

The flow of work during a migration looks like this for HMM:
```
UVM_VA_BLOCK_SERVICE_LOCKED
-GET_PREFETCH
-UVM_HMM_VA_BLOCK_SERVICE_LOCKED
--MIGRATE_VMA_SETUP
--UVM_HMM_GPU_FAULT_ALLOC_AND_COPY
---DMAMAP_SRC_SYSMEM_PAGES
----HMM_VA_BLOCK_CPU_PAGE_POPULATE
---UVM_VA_BLOCK_SERVICE_COPY
--MIGRATE_VMA_PAGES
--UVM_HMM_GPU_FAULT_FINALIZE_AND_MAP
---UVM_VA_BLOCK_SERVICE_FINISH
---SYNC_PAGE_AND_CHUNK_STATE
--MIGRATE_VMA_FINALIZE
```
While the UVM path is more simple:
```
UVM_VA_BLOCK_SERVICE_LOCKED
-GET_PREFETCH
-UVM_VA_BLOCK_SERVICE_COPY
-UVM_VA_BLOCK_SERVICE_COPY
```
This is because the driver still does the migration, the kernel just does some work bookkeeping in order to orchestrate a safe migration. Therefore, the driver still needs to call UVM_VA_BLOCK_SERVICE_COPY and UVM_VA_BLOCK_SERVICE_FINISH, while also coordinating with the kernel through MIGRATE_VMA_* calls. Other functions listed will just do work in order to prepare communication between the driver and kernel.

[fill_dst_pfns](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/kernel-open/nvidia-uvm/uvm_hmm.c#L1967) also is a important function in the driver for future work. 

## Overlapping

When synchronous faults occur they are handled as batches within each va_block (512 pages). Therefore when UVM_VA_BLOCK_SERVICE_LOCKED is called, it may contain multiple faults that are separated from each other. Ex. pages[0-32, 64-96]. UVM handles these faults easily by utilizing a series of maps. These maps contain information about which pages of the va_block are faulting, resident, or have already migrated. Though, the kernel functions (MIGRATE_VMA_*) do not accept any handling for maps. Therefore, the driver will migrate from the start of the first fault to the end of the last fault. This causes overlapping bookkeeping for applications which have random accesses. More data can be found in this [poster](https://pasc25.pasc-conference.org/presentation/?id=posC102&sess=sess150).

Here is an example where I faulted pages: {0-16, 256-272, 512-528, 768-784}. This faults two regions on two different va_blocks. First va_block: {0-16, 256-272}, Second va_block: {512-528, 768-784}. We can see in this screenshot below that UVM handles this fine. Though HMM selects the first and last faulted page from each va_block in order to create a region. First va_block: {0-272} Second va_block: {512-784}. This causes unnecessary bookkeeping for almost 500 pages! In our tests, a worst case was found where multiple pages were bookkept **seven** times.

![image](https://github.com/user-attachments/assets/795e6470-76a8-4fb3-98fd-f571f383e0b3)

I made a custom driver that eliminates this overlap during random access applications. Though, if not all of the allocated pages are migrated the machine will crash or have floating zombie memory usage. 

## Further Work

Bug 3368756 in the driver relates to the fact that HMM cannot handle large pages/THP. With the patch mentioned above, we now have support for these huge pages. My job now is to make sure that the driver is creating THPs that are referenced by the dst_pfns. Then, marking them with the MIGRATE_COMPOUND flag. This would allow for the kernel to handle these migrations using the THPs and therefore granting us better performance. There are many places where the Bug 3368756 are referenced but uvm_hmm.c::2066 seems to be the place to start. 