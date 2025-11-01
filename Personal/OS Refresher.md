
- **Virtual memory**: Programs don’t see real RAM addresses. They see **virtual addresses**. The OS + hardware (MMU, memory management unit) translates those to physical addresses.
    
- **Page tables**: Translation happens in fixed-size chunks called **pages** (usually 4KB). The OS maintains a **page table** that maps virtual pages → physical frames.
    
- **TLB (Translation Lookaside Buffer)**: Looking up the page table in RAM for every access would be glacial. So the CPU has a tiny cache—the **TLB**—that stores recent virtual→physical translations.
    
    - If hit: fast.
        
    - If miss: walk the page table, update TLB (can be slow).
        
- **Memory mapping**: OS can map files/devices into memory space (using `mmap` in Linux). The process then reads/writes as if it’s RAM, but the data might actually live on disk until paged in.
    
- **Page faults**: If a virtual page isn’t in RAM, hardware triggers a **page fault**. The OS decides: bring it in from disk, or kill the process if it’s invalid.
    
- **Caches**: After physical address is resolved, the CPU still doesn’t usually touch DRAM directly. It checks **L1/L2/L3 caches** first.

Virtual address → TLB lookup → page table walk if miss → physical address → caches → DRAM (if needed).

![[Pasted image 20250912005504.png]]