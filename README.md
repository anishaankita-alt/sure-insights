# School onboarding dashboard

## 1. Connect the sheet (script.google.com)
1. New project. Replace `Code.gs` with `apps-script/Code.gs`.
2. Project Settings (gear) > Script properties. Add:
   - `SHEET_ID`: the long ID in your sheet URL, between `/d/` and `/edit`
   - `ACCESS_CODE`: a long passphrase of your choice (16+ characters)
3. In the editor, Deploy > New deployment > Web app. Execute as **Me**, access **Anyone**. Authorise.
4. Copy the URL ending in `/exec`.

## 2. Go live (github.com)
1. Put that URL in `config.js`.
2. Create a repository. Add file > Upload files: `index.html`, `config.js`, `README.md` and the `apps-script` folder. Commit.
3. Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.
4. After a few minutes the site address appears on that page. Open it and enter the access code.

## Notes
- Sheet edits appear within about 30 seconds. No re-upload needed.
- Never commit the access code or an exported copy of the sheet.
- Anyone with the code can see school, contact and status data. Change `ACCESS_CODE` to remove access.
- After editing `Code.gs`: Deploy > Manage deployments > Edit > New version.
