# ClickWave for Scoop

Install the latest package from this ClickWave-maintained bucket on Windows x64.

```powershell
scoop bucket add clickwave https://github.com/voidrixde-coder/scoop-clickwave
scoop install clickwave/clickwave-np
```

```powershell
scoop uninstall clickwave-np
```

Scoop downloads the original ClickWave installer from [GitHub Releases](https://github.com/voidrixde-coder/ClickWave/releases/latest) and compares its SHA-256 with the package manifest. Use one installation of ClickWave per Windows account so the installer and Scoop share a single app registration.

Report app or package issues in the [ClickWave issue tracker](https://github.com/voidrixde-coder/ClickWave/issues).
