## function description : AllocateMemory(IntPtr address,uint size,AllocationType allocationtype,MemoryProtection protection)

### How to use
* AllocateMemory(IntPtr address,uint size,AllocationType allocationtype,MemoryProtection protection)
* Allocates memory to attatched process. Returns assigned address, or automatically assigned address if the address parameter is empty.

### Example
<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("csgo");
    var v = m.AllocateMemory(IntPtr.Zero,0x128,EMem.AllocationType.Commit,EMem.MemoryProtection.PAGE_EXECUTE_READWRITE);
    MessageBox.Show("Memory allocated : 0x" + v.ToString("x2"));



