# Athens → San Francisco · Ironman 70.3 Training Trek

A one-page dashboard where two (or more) athletes log swim, bike and run workouts. All the miles add up into one virtual trip from Athens, GA to San Francisco, CA (about 2,609 miles).

## Put it on GitHub Pages (about 5 minutes)

1. Create a new **public** repository on GitHub (for example `ironman-trek`).
2. Upload `index.html` (and this README) to the repository.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then pick **main** and **/ (root)**, and click Save.
4. After about a minute the site is live at `https://<your-username>.github.io/ironman-trek/`.

## Share the data between you and your brother

Without this step, workouts are saved only in the browser where they were entered. With it, both of you read and write the same `data.json` file in the repository.

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. For *Repository access*, choose **Only select repositories** and pick this repo.
3. Under *Permissions*, set **Contents** to **Read and write**.
4. On the dashboard, click **⚙ Settings**, paste the token, then click **Test connection** and **Save settings**.

Each of you does this once on each phone or computer you use. Your brother can make his own token if you add him as a collaborator (**Settings → Collaborators**), or you can share one token with him privately.

The token is kept only in that browser's local storage. It is never written into the repo. Never commit a token to the repository.

Every workout you save becomes a small commit to `data.json`, so the repo's history is your training log too.

## Notes

- **Distance counting:** by default every mile counts the same. You can change the swim, bike and run multipliers in Settings (some teams count one swim mile as four).
- **Backup:** Settings → Export downloads `data.json`. Import restores it.
- **Changing the route:** edit the `ROUTE` list near the top of the `<script>` in `index.html`. Each stop has a cumulative mile marker and coordinates.
