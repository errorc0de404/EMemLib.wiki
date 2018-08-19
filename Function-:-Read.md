## Function description : Read<Type>(IntPtr Address,int[] offsets = null)

### How to use
* Parameter 'offsets' is optional.
* Address without offset : m.Read<Type>(pAddress)
* Address with offset : m.Read<Type>(pAddress, int[] { offsets })

### Example
<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("csgo");
    float[] fViewMatrix = new float[16];
    for(int i = 0; i < 16; i++)
        fViewMatrix[i] = m.Read<float>(pClientBase + iOffsetViewMatrix + i * 0x04);

<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("csgo");
    int[] iHealthList = new int[10];
    for(int i = 0; i < 10; i++)
        iHealthList[i] = m.Read<int>(pClientBase + iOffsetEntitybase, new int[] { 0xEC, i * 0x04, 0x3C };);