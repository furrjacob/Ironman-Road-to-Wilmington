# How Far North? · Ironman 70.3 Training Trek

A one-page dashboard where two athletes log swim, bike and run workouts. Their combined route miles move one marker north along a virtual route from Athens, GA through Chapel Hill and Wilmington, then on to Prudhoe Bay, AK (about 6,137 route miles). It's styled like a retro road-racing game: a beach-themed head-to-head race strip, and a pixel course map where your combined rider moves north. The map, fonts and art are all built into `index.html`, so it needs no outside services.

**Garage:** each rider has a pixel character that looks like them (hair, beard, glasses, freckles and colors are all adjustable). Tap the character to make it jump and talk, or switch it between Hang and Swim. **Try-on mode** lets you preview any locked gear without saving it. Training milestones unlock gear in six slots plus a trophy case. Unlocks use **raw miles**, except the Back slot, which uses **route miles**. Items marked ⏱ are pace or time goals, so log a pace with each workout.

## Put it on GitHub Pages (about 5 minutes)

1. Create a new **public** repository on GitHub (for example `ironman-trek`).
2. Upload `index.html` (and this README) to the repository.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then pick **main** and **/ (root)**, and click Save.
4. After about a minute the site is live at `https://<your-username>.github.io/ironman-trek/`.

## Share the data between you and Owen

Without this step, workouts are saved only in the browser where they were entered. With it, both of you read and write the same `data.json` file in the repository.

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. For *Repository access*, choose **Only select repositories** and pick this repo.
3. Under *Permissions*, set **Contents** to **Read and write**.
4. On the dashboard, click **⚙ Pit stop**, paste the token, then click **Test** and **Save**.

Each of you does this once on each phone or computer you use. Owen can make his own token if you add him as a collaborator (**Settings → Collaborators**), or you can share one token with him privately.

The token is kept only in that browser's local storage. It is never written into the repo. Never commit a token to the repository.

Every workout you save becomes a small commit to `data.json`, so the repo's history is your training log too.

## Notes

- **Raw vs. route miles:** raw miles are what you actually covered. Route miles = raw × multiplier (bike ×1, run ×3, swim ×12), and they move the map. Change the multipliers in ⚙ Pit stop.
- **Swims:** enter yards (or meters). The page converts them to raw and route miles automatically.
- **Backup:** ⚙ Pit stop → Export downloads `data.json`. Import restores it.
- **Reset:** ⚙ Pit stop → Clear all workouts deletes every logged workout (from GitHub too, if connected) and takes off earned gear. Names, race date and looks stay.
- **Changing the route:** the stops are built into the `ROUTE` list in `index.html`. Ask Claude to regenerate it if you want different stops, since the map positions are precomputed.
