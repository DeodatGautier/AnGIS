# AnGIS

AnGIS helps field teams study mosquito ecology and population genetics. Record samples, GPS positions and photographs on Android, then use an XLSX workbook to compare sites and genotypes on Windows. Both applications have English and Russian interfaces.

## Downloads

| Platform | Install | Release notes | Verify |
| --- | --- | --- | --- |
| Windows 10 or 11, x64 | [AnGIS 0.5.8 installer](https://github.com/DeodatGautier/AnGIS/releases/download/v0.5.8/AnGIS-Setup-0.5.8-x64.exe) | [Windows 0.5.8](https://github.com/DeodatGautier/AnGIS/releases/tag/v0.5.8) | [SHA-256](https://github.com/DeodatGautier/AnGIS/releases/download/v0.5.8/AnGIS-Setup-0.5.8-x64.exe.sha256) |
| Android 8.0 or later with an up-to-date WebView | [AnGIS Mobile 0.2.17 APK](https://github.com/DeodatGautier/AnGIS/releases/download/mobile-v0.2.17/AnGIS-Mobile-0.2.17.apk) | [Android 0.2.17](https://github.com/DeodatGautier/AnGIS/releases/tag/mobile-v0.2.17) | [SHA-256](https://github.com/DeodatGautier/AnGIS/releases/download/mobile-v0.2.17/AnGIS-Mobile-0.2.17.apk.sha256) |

[All releases](https://github.com/DeodatGautier/AnGIS/releases) · [Report a problem](https://github.com/DeodatGautier/AnGIS/issues)

This repository distributes the applications and their documentation. The application source code is private. GitHub’s automatic “Source code” archives contain the repository files. Choose the EXE or APK above to install AnGIS.

## What changed

Both apps now stop an older edit from overwriting a sample that changed elsewhere. Copy the edits you want to keep before reopening the sample. Frequency reports distinguish samples with the same name, and a precipitation total requires a complete series of daily values. MapTiler Hybrid shows tiles as soon as they are ready and reuses them when you return to the layer.

- [Windows changes since 0.5.5](https://github.com/DeodatGautier/AnGIS/releases/tag/v0.5.8) cover visible check marks, safer cancellation of imports and exports, and recovery of the local climate server.
- [Android changes since 0.2.13](https://github.com/DeodatGautier/AnGIS/releases/tag/mobile-v0.2.17) cover draft recovery, saving the first photos, rapid screen changes and system Back on Android 17.

## Install or update

**Windows.** Close AnGIS. Back up `%LOCALAPPDATA%\AnoGIS` or the folder set in `ANOGIS_DATA_DIR`. The historical folder name is intentional. Copy the original photos separately because the database stores file paths. Run the EXE over your current installation. The default installation folder is `%LOCALAPPDATA%\Programs\AnGIS`. Python and administrator rights are unnecessary.

**Android.** Save a full field ZIP outside the app before updating. If a linked photo cannot be read, resolve the reported problem and create the ZIP again. Install the APK over the previous version to keep your data and drafts. **Uninstalling the app removes its local data.** If Android reports a signature conflict, keep the installed app and check the download. This is a signed debug APK for direct installation and field testing. Update Android System WebView or Chrome before opening the map. The original Chrome 69 engine on some Android 8 devices cannot run the interface.

To verify a download in PowerShell, run the matching command in your downloads folder. Compare the entire result with the first value in the matching `.sha256` file.

```powershell
Get-FileHash -Algorithm SHA256 .\AnGIS-Setup-0.5.8-x64.exe
Get-FileHash -Algorithm SHA256 .\AnGIS-Mobile-0.2.17.apk
```

## From fieldwork to analysis

1. **Record a sample.** Enter the sample name, region, latitude, longitude and date. The expedition name is optional. On Android you can take a GPS reading or long-press the map. Forms, filters and statistics work offline.
2. **Add observations and individuals.** Leave unknown measurements blank. Enter `0` for a measured zero. The manual total is independent of the number of individual records. Record larval instars and pupae separately.
3. **Explore the map.** Both versions offer seven online base maps, the World Ecosystems overlay and markers coloured by species, year or biotope. Terrain uses OpenTopoMap. After a network interruption, visible map tiles reload when the connection returns. Above zoom 17, Terrain enlarges the available tiles.
4. **Compare climate and field observations.** Windows includes ten local climate layers covering five measures in two colour ranges. Select a layer and check the period in its legend. The local server starts automatically. The Android APK omits these rasters. Online maps and environmental lookups require internet access.
5. **Analyse genotypes.** Filter samples by environmental conditions, species or genotype. Check the visible samples you want to analyse. Species and genotype filters apply to the same individual. Compare frequencies by chromosome arm and species, check the expected counts for χ² tests, then export tables in CSV or XLSX.

## Exchange data without losing links

Each device keeps its own database. Use an XLSX workbook with a `Sites` sheet and an optional `Individuals` sheet to transfer records in either direction. On Windows, a UTF-8 CSV imports sites only. Try this example in a test database.

```csv
sample_name,latitude,longitude,date,region
001,55.75,37.62,2025-07-14,Demo
```

- Store names such as `001` as text in Excel. AnGIS matches a sample by name, calendar day and coordinates rounded to six decimal places. It ignores case and outer spaces in names. A saved timestamp such as `2025-07-14T00:15:00+05:00` matches `2025-07-14` without a time zone conversion.
- For each individual, include `species`, `sex` (`M` or `F`) and the parent fields `site_sample_name`, `site_date`, `site_latitude` and `site_longitude`. Preserve the individual’s `display_id` within its sample.
- Check the preview and try a copy first. Matches are skipped by default. When overwriting, an omitted column keeps the stored value. A blank cell in a supplied optional column can clear it. Existing individuals omitted from the workbook and linked photographs remain attached.
- Keep the Android ZIP as a separate backup of the database, GPS information, environmental data and all linked photos. The desktop importer reads tables. It cannot restore a mobile ZIP.

## Support and credits

When reporting a problem, include the app and operating system versions, steps to reproduce it and the expected and actual results. For maps, add the layer, zoom level and WebView version if applicable. Remove sensitive coordinates and personal information from screenshots and examples.

Alexander Kurilov · Anton Moskaev  
Developed for the Federal State University of Education.
