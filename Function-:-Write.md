## Function description : Write<Type>(IntPtr Address,Type data,int[] offsets = null)

### How to use
* Parameter 'offsets' is optional.
* Address without offset : Write<Type>(IntPtr Address,Type data,int[] offsets = null)
* Address with offset : Write<Type>(IntPtr Address,Type data,int[] offsets = null)


### Example
<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("csgo");
    m.Write<int>(pClientBase + iOffsetForceshoot,5);

<!-- tsk -->
    EMem m = new EMem();
    m.OpenProcess("csgo");
    float[] fAngle = GetAngle();
    m.Write<float>(pEngineBase + iOffsetAngle,fAngle[0],new int[] { 0x4D10 });
    m.Write<float>(pEngineBase + iOffsetAngle,fAngle[1],new int[] { 0x4D14 });

