## Function description : GetModuleBase(string ModuleName)

### How to use
* GetModuleBase(string ModuleName)
* Returns IntPtr value of  entered module's base address.

### Example
<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("csgo");
    IntPtr pEngineBase = m.GetModuleBase("engine.dll");

