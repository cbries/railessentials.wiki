In the installation directory of `RailEssentials` (e.g. `C:\Users\[YOUR USERNAME]\AppData\Local\Programs\RailEssentials`) the `startImporter.bat` can be used to import your already available [`RocRail`](https://wiki.rocrail.net/doku.php) plan. The magic of the file is an additional parameter to start the `railessentials.exe` server application:

> .\railessentials.exe --importer --browser --cfg railessentials.json

`--importer` will open an import dialog. Select your `plan.xml` used by `RocRail` and click `Import`.

![RocRail Importer](https://raw.githubusercontent.com/cbries/railessentials/master/docs/assets/img/rocrail-importer.png)

In the directory `[install dir]\Demos\Rocrail\RocrailDemo` the original example plan of `RocRail` is included and after import the `RailEssentials` variant will look like this:

![RocRail Import Result](https://raw.githubusercontent.com/cbries/railessentials/master/docs/assets/img/rocrail-importer-result.png)