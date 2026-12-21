> [!IMPORTANT]
> **The commercial version is now in closed beta.**
> If you’d like to test it or learn more, email me at [cagataybkn@gmail.com](mailto:cagataybkn@gmail.com).

# MCP Server for SolidWorks

This repository is archived. I’ve ended development of this open-source version and am keeping the code available for reference. Thank you to everyone who tested it, shared feedback, or contributed.

The server connected AI assistants to SolidWorks through the Model Context Protocol (MCP). It could build 3D parts from feature descriptions and reconstruct parts from 2D technical drawings.

## Running the included build

The prebuilt server in `execution/solidworks/SolidworksExecution/bin/Debug/` does not include the SolidWorks interop DLL; it comes with your SolidWorks installation. Before running it:

1. Copy `SolidWorks.Interop.sldworks.dll` from `C:\Program Files\SOLIDWORKS Corp\SOLIDWORKS\api\redist\` into that `bin/Debug/` folder.
2. If the DLL's version is not `34.3.2.3`, set `newVersion` under `SolidWorks.Interop.sldworks` in `SolidworksExecution.exe.config` (same folder) to your version. To read it:

   ```powershell
   [Reflection.AssemblyName]::GetAssemblyName("C:\Program Files\SOLIDWORKS Corp\SOLIDWORKS\api\redist\SolidWorks.Interop.sldworks.dll").Version.ToString()
   ```

Building from source with Visual Studio copies the DLL automatically.

## License

Copyright © 2025–2026 Çağatay Bakan.

The code in this repository is licensed under the [GNU Affero General Public License v3.0](./LICENSE). A separate commercial license is available for proprietary use. For licensing inquiries, [contact me by email](mailto:cagataybkn@gmail.com).
