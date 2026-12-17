# RamanAnalyzer for iPhone

`index.html` is the whole app (analysis, chart and layout in one file). The other files let it
install on the Home Screen and keep working offline.

## Putting it on the iPhone

The app has to be served from a web address once. Any free static host works, for example:

- **GitHub Pages**: create a repository, upload the five files in this folder
  (`index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`),
  then Settings → Pages → deploy from the main branch.
- **Netlify Drop** (app.netlify.com/drop): drag this folder onto the page and sign up for a free
  account so the site is kept.

Then on the iPhone: open the address in Safari → Share → **Add to Home Screen**. After the first
visit it runs offline.

## First run

1. Copy `newRaman.golden` (or `Raman.golden` + `CrystalInfo.dat`) to iCloud Drive or the phone.
2. In the app: **Files** tab → **Load golden file**. It takes a few seconds and is kept on the
   phone, so this is needed only once.
3. Calibration: on the Files tab, **Import calibration files** takes `serialNumber.cal` / `.cal2` (or `cal.txt` /
   `cal2.txt`) from the PC, which come first, and older `serialNumber.quartz` / `.diamond` (or `calibrate.txt` /
   `calibrate2.txt`), which are converted for the fixed SPC reader, exactly as on the PC. Targets: quartz 464,
   diamond 1333 cm-1. Calibration stored by earlier versions of this app is converted once, automatically.

Spectra (`.spc`, `.csv`, `.txt`, `.fsv`, `.rruff`) are opened with **Open**, from iCloud Drive,
the phone, or email attachments saved to Files.

## Match window

The **Match window** box under the buttons limits matching to the range you choose (100–2000 cm-1).
Type the two limits, or zoom the chart to the part you want and tap **Use zoomed range**. The parts
outside the window are shaded on the chart. Tap **Match** again to apply it; **Full range** goes back
to 100–2000.

## Differences from the PC version

- Files the PC wrote automatically (`.csv` from SPC, `.fsv`, `.peaks`, `.resampled`, the `.jpeg`
  graph) are saved on request from the Files tab and **Save graph**, through the iPhone share sheet.
- The new calibration applies to the next spectrum opened (no restart needed).
- Database-building tools (golden list editing, LRD/RRUFF conversion) and the manual Remove Spikes command are not included (Auto DeSpike for SPC files is kept).
- Fixed: the "renormalize inside window" sum covered the wrong range when the window minimum was
  above 100 (and nothing at all for narrow windows above about 1050 cm-1). Rankings are unchanged where
  the PC version worked, but scores in a narrowed window can differ from the PC.
- The garnet Calcic and Chemistry commands are not included; instead the match details show
  "NN% calculated Pyrope" (Almandine, Spessartine or Pyrope match, after Background) or
  "NN% calculated Grossular" (Grossular or Andradite match), with the PC version's formulas.

## Changes of 15 Dec 2026 (same as the PC version)

- SPC files are read by their own layout: the old reader paired each amplitude with the frequency two
  points higher (about 5 cm-1). Recalibrate, or import the PC's new `.cal` / `.cal2` files.
- **CZ** switch (next to the serial number): ALS background, match window 150–800 cm-1, renormalize inside
  it; turning it off restores the earlier window.
- Matching allows small shifts: ±30 cm-1 for cubic zirconia entries, ±4 cm-1 for everything else.
- Moving window half size and Move sample spectrum are hidden (half size fixed at 20), as on the PC.
- Reload `newRaman.golden` on the Files tab to get the two new cubic zirconia references (R110112, X080012).

- Reads the newer `newRaman.golden` layout (NAME#/LOCALITY=/CHEMISTRY= blocks) as well as the
  original `Raman.golden` + `CrystalInfo.dat`.

## Changes of 16 Dec 2026

- Olivine (Forsterite/Fayalite match): % calculated forsterite from the ~838-857 cm-1 band (Breitenfeld et al. 2018).
- Plagioclase (Albite...Anorthite match): calculated An from the 478/507 cm-1 band pair and the 507 band width (Bersani et al. 2018).
- Both need Background first. The "Garnet" line under the match is now "Composition". Cache raman-v3.
- Plagioclase now uses a two-band fit (the ~485 band of calcic plagioclase is only a shoulder at Ahura resolution) and removes the Ahura line width (8.8 cm-1) from the 507 band width for .spc files. Olivine: below Fo 50 is reported as outside the calibration.
- Carbonates (calcite, dolomite, ankerite, magnesite, siderite): Mg# from the ~280-331 cm-1 band (line fitted to Kim et al. 2021 Table 1). Cache raman-v4.
- Grossular: fitted top of the 510-556 cm-1 band (replaces the switch above 50%); when two bands are there (orientation), the one agreeing with the ~820 band is used; note when over 100%. Cache raman-v5.
- Calibration: band centres are fitted (not the highest data point); diamond target is now 1332.5 cm-1 (was 1333; a stored 1333 is read as the old vanilla value). Cache raman-v9.
- Database chemistry is shown with real subscripts and superscripts (RRUFF _..._ and ^...^). Cache raman-v10.
