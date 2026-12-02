# My vBook extensions

Add this link in vBook as an extension source (replace YOUR_USER / YOUR_REPO):
https://raw.githubusercontent.com/suppcuti/vbook-ext-suppcuti/master/plugin.json

Update an extension:
1. Edit the scripts, set "version" in the zip's plugin.json to N+1, rebuild hentairead/plugin.zip
2. Set the same "version" N+1 in this repo's plugin.json (the entry for that extension)
3. Commit and push, then vBook > Updates > refresh
