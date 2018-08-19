## function description : SetProtection(IntPtr address, uint size, MemoryProtection protection)

### How to use
* SetProtection(IntPtr address, uint size, MemoryProtection protection)
* Returns true if succeed, false if failed.

### Example
<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("Overwatch");
    IntPtr pExebase = m.GetModuleBase("Overwatch.exe");
    m.SetProtection(pExebase, 0x1000000, EMem.MemoryProtection.PAGE_READWRITE);



