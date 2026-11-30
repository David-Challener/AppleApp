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
3. Calibration starts at this spectrometer's values (quartz 467.351, diamond 1335.735, from
   `calibrate.txt` and `calibrate2.txt`). Change them on the Files tab if you recalibrate on the PC.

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
- The garnet Calcic and Chemistry calculations are not included.

- Reads the newer `newRaman.golden` layout (NAME#/LOCALITY=/CHEMISTRY= blocks) as well as the
  original `Raman.golden` + `CrystalInfo.dat`.
