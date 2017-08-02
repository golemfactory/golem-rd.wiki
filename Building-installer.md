## LINUX

To build Linux release you need to:
1. Build UI
   * `npm install`
   * `npm tun compile`
   * `npm run dist`
   * `cd dist`
   * `tar -zcvf linux-unpacked.tar.gz linux-unpacked`

2. Build golem core
   * `python3 setup.py pyinstalller`

3. Put
   * `golem-linux.tar.gz` in [[new release||https://github.com/golemfactory/golem/releases]]
   * `linux-unpacked.tar.gz` in [[new release||https://github.com/golemfactory/golem-electron/releases]]

4. That's all. `install.sh` will automatically download newest release from repos

---
NOTE. For tests you can pass both `UI` and `core` packages to the `install.sh` script:

```
Usage: install.sh [<option> ...]

Options:
   -g, --golem           package with Golem
   -u, --ui              package with UI
   -d, --deps-only       Install only dependencies without Golem
   -h, --help            print this message
```



## Windows
1. Build UI
   * `npm install`
   * `npm tun compile`
   * `npm run dist`

2. Copy `%ELECTRON_DIR%/dist/win_unpacked` dir to `%GOLEM_REPO%/Installer/Installer_Win/deps`

3. Download newest release of [[HyperG||https://github.com/mfranciszkiewicz/golem-hyperdrive/releases]], unpack it and copy `hyperg` dir to `%GOLEM_REPO%/Installer/Installer_Win/deps`

3. Download dependencies mentioned on the top of the `%GOLEM_REPO%/Installer/Installer_Win/install_script.iss` and put all of them into `%GOLEM_REPO%/Installer/Installer_Win/deps`
   * [[vc_redist.x86.exe||https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017]]
   * [[DockerToolbox.exe||https://download.docker.com/win/stable/DockerToolbox.exe]]
   * [[geth-windows-amd64-1.6.7-ab5646c5.exe||https://gethstore.blob.core.windows.net/builds/geth-windows-amd64-1.6.7-ab5646c5.exe]]

4. Launch `InnoSetup` and open `%GOLEM_REPO%/Installer/Installer_Win/install_script.iss` (NOTE. Make sure that repo path in the 12 line is set properly)

5. Compile script (Ctrl+F9 or `Build`->`Compile`)

6. Golem core will be automatically compiled and `.exe` file will be created in `%GOLEM_REPO%/Installer/Installer_Win/` directory