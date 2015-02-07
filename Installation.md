Download latest package from **_packages** folder and copy the downloaded file to your MODX **core/packages/** folder.

Open the MODX manager and go to the **System/Package Management** and search for local packages. **Git Package Management** package should appear in the list.

Install the package.

Go to the **System/System Settings**, filter by **GitPackageManagement** namespace and set value for **Packages directory** setting.

**Folder that are required as writable:**
- _build
- core/components/{lowCaseName}/model/{lowCaseName}