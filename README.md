# gta-v-gold-checklist

Every GTA V mission has its own gold-medal requirement, and it is easy to lose track of which ones you have cleared. This checklist lists the gold-medal requirement for each mission and remembers the ones you have already cleared.

- **Every mission.** Each mission lists its gold-medal requirements as checkboxes.
- **Filter what is left.** Search by mission, medal or character, and filter by category and status.
- **Progress.** A percentage and counts of requirements checked and missions cleared.
- **Remembers progress.** Cleared requirements stay ticked when you come back.

## Run it

The page loads its assets from `/gta-v-gold-checklist/`, so serve the parent folder and open that path:

```sh
mkdir -p site && ln -sfn ../gta-v-gold-checklist site/gta-v-gold-checklist
python3 -m http.server 8000 --directory site
# open http://localhost:8000/gta-v-gold-checklist/
```

Served at [ericspencer.us/gta-v-gold-checklist/](https://ericspencer.us/gta-v-gold-checklist/)
via GitHub Pages. The path resolves to this repo, not to the main site repo.
