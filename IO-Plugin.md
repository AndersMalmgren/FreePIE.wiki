You can write and read values to and from FreePIE 1.0.355.0 or greater.

This is a generic way of games and software to support a wide range of trackers

The source code for the client library can be found [here](https://github.com/AndersMalmgren/FreePIE/tree/master/Lib/IO).

Do not include the dll in your software, this makes it harder for the FreePIE team to upgrade the client library, instead read the path to the FreePIE folder from window registry. Load the path using win32
```
SetDllDirectory
```

Using C#
```csharp
internal class Program
{
    [StructLayout(LayoutKind.Sequential)]
    private struct Data
    {
        public float Yaw;
        public float Pitch;
        public float Roll;

        public float X;
        public float Y;
        public float Z;
    }

    [DllImport("kernel32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    private static extern bool SetDllDirectory(string lpPathName);

    [DllImport("freepie_io.dll")]
    private static extern int freepie_io_6dof_slots();

    [DllImport("freepie_io.dll", CallingConvention = CallingConvention.Cdecl)]
    private static extern int freepie_io_6dof_read(int index, int length, out Data data);

    private const int ReadFromIndex = 0;

    private static void Main(string[] args)
    {
        SetFreePIEDllPath();

        var slots = freepie_io_6dof_slots();

        if (ReadFromIndex >= slots)
            throw new Exception("Trying to read from an invalid slot");

        while (true)
        {
            Data data;
            var result = freepie_io_6dof_read(ReadFromIndex, slots, out data);
            if(result != 0)
                Console.WriteLine("Yaw: {0}, Pitch: {1}, Roll: {2}, X: {3}, Y: {4}, Z: {5}", data.Yaw, data.Pitch,
                                data.Roll, data.X, data.Y, data.Z);
        }
    }

    private static void SetFreePIEDllPath()
    {
        var path = Registry.GetValue(@"HKEY_CURRENT_USER\Software\FreePIE", "path", string.Empty) as string;
        SetDllDirectory(path);
    }
}
```