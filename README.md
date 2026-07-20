# Pa11y Test

## Sample Test URL

```text
https://www.cledepeaubeaute.com/
```

---

# Pa11y Commands Reference

## 1. Run a Basic Accessibility Scan

Runs a basic accessibility audit on the specified website using Pa11y's default settings.

```powershell
pa11y https://www.cledepeaubeaute.com/
```

---

## 2. Run Accessibility Scan Using Both HTML_CodeSniffer and Axe

Runs the accessibility audit using both the HTML_CodeSniffer and Axe accessibility engines.

```powershell
pa11y https://www.cledepeaubeaute.com/ --runner axe --runner htmlcs
```

---

## 3. Generate a CSV Report

Exports the accessibility issues in CSV format for further analysis in spreadsheet applications.

```powershell
pa11y https://www.cledepeaubeaute.com/ --reporter csv > reports/report.csv
```

---

## 4. Generate a JSON Report

Exports the accessibility scan results in JSON format, which is useful for automation and integrations.

```powershell
pa11y https://www.cledepeaubeaute.com/ --reporter json > reports/report.json
```

---

## 5. Capture a Screenshot During the Scan

Captures a screenshot of the webpage while the accessibility scan is running.

```powershell
pa11y https://www.cledepeaubeaute.com/ --screen-capture reports/screenshot.png
```

---

# Generating an HTML Report

## 6. Install the HTML Reporter (Global Installation)

Installs the HTML reporter globally so it can be used from any project.

```powershell
npm install -g pa11y-reporter-html
```

---

## 7. Install the HTML Reporter (Project Installation)

Installs the HTML reporter only for the current project.

```powershell
npm install --save-dev pa11y-reporter-html
```

---

## 8. Generate an HTML Report

Creates an HTML accessibility report and saves it to the specified location.

```powershell
pa11y https://www.cledepeaubeaute.com/ --reporter html > reports/report.html
```