# Instagram Unfollower Tools

Two small scripts you run in your browser's developer console while logged in to Instagram on the web.

| File | What it does |
|------|--------------|
| `check who doesn't follow you back` | Lists everyone **you follow who doesn't follow you back**. |
| `unfollow them in safe batches` | Unfollows people from that list in **small, safe batches**. |

Nothing is installed and nothing is sent anywhere except to instagram.com. The scripts use your own logged-in session to read your own followers/following lists. They never ask for your password.

> **Use at your own risk.** These scripts are not official Instagram tools and may go against Instagram's terms. Instagram can rate-limit or temporarily restrict accounts that follow or unfollow too fast, so the unfollow script is deliberately slow. Only paste code into your console if you understand it or trust where it came from.

---

## Before you start

- Use a desktop browser (Chrome, Edge, Firefox or Safari). It will not work in the Instagram phone app.
- Log in at **instagram.com** in that browser.
- Stay on instagram.com in the same tab for the whole process. **Don't refresh the page** between step 1 and step 2, or you'll lose the list.

---

## How to open the Console

| Browser | Mac | Windows |
|---------|-----|---------|
| **Chrome / Edge** | `Cmd + Option + J` | `Ctrl + Shift + J` |
| **Firefox** | `Cmd + Option + K` | `Ctrl + Shift + K` |
| **Safari** | First enable it: Safari > Settings > Advanced > tick "Show features for web developers". Then press `Cmd + Option + C`. | Not available |

You can also press **F12** on Windows, or right-click the page and choose **Inspect**, then open the **Console** tab.

### If pasting is blocked

Chrome and Edge block pasting at first. In the Console, **type by hand** (don't copy-paste it):

```
allow pasting
```

Press Enter, then paste the script as normal. (Firefox shows a similar warning and asks you to type `allow pasting` too.)

---

## Step 1: Find who doesn't follow you back

1. Open `check who doesn't follow you back` in a text editor (TextEdit on Mac, Notepad on Windows).
2. Select all and copy: `Cmd + A`, `Cmd + C` on Mac, or `Ctrl + A`, `Ctrl + C` on Windows.
3. On instagram.com, open the Console (see above).
4. Paste with `Cmd + V` (Mac) or `Ctrl + V` (Windows), then press **Enter**.
5. Wait. The console shows progress like `followers: 300 loaded...`. With about 5000 followers this takes a minute or two.
6. When it finishes you'll see a table of people who don't follow you back, with links to their profiles.

If you see `Rate limited... waiting 60s`, that's normal. Just wait.

### Copy the list as plain text (optional)

Paste this into the Console and press Enter, then paste anywhere you like:

```js
copy(window.notFollowingBack.map(u => u.username).join("\n"))
```

---

## Step 2 (optional): Unfollow them in safe batches

Do this **in the same tab**, right after step 1, without refreshing.

1. Open `unfollow them in safe batches` in a text editor.
2. Edit the settings at the top if you want:

   | Setting | Meaning |
   |---------|---------|
   | `DRY_RUN = true` | Only shows who would be unfollowed. Nothing happens. |
   | `LIMIT = 30` | How many people to unfollow per run. |
   | `MIN_DELAY_S` / `MAX_DELAY_S` | Random wait between unfollows, in seconds. |
   | `KEEP = []` | Usernames you never want to unfollow, for example `["bestfriend", "favoriteartist"]`. |

3. Copy the whole file and paste it into the Console, then press **Enter**.
4. It prints the list of people it would unfollow. Check it. Add anyone you want to keep to `KEEP`.
5. When you're happy, change `DRY_RUN = true` to `DRY_RUN = false`, copy and paste again, and press Enter.
6. It unfollows people one by one with random pauses. Leave the tab open until it prints `Finished`.

### Tips for staying safe

- Do about **30-50 unfollows per day**, not hundreds at once.
- If it prints `STOPPED: Instagram pushed back`, wait several hours before trying again.
- Unfollowing a **private** account means you'd need to send a new follow request to undo it.
- To do the next batch, run step 1 again (the list changes), then step 2.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `SyntaxError: Unexpected identifier 'pasting'` | You pasted `allow pasting` instead of typing it by hand. Type it manually. |
| `Could not find your user id` | You're not logged in, or you're not on instagram.com. |
| `Run check who doesn't follow you back first` | Run step 1 in the same tab without refreshing. |
| `The list has no ids` | Use the latest version of `check who doesn't follow you back` and run it again. |
| HTTP 429 or "Rate limited" | Instagram wants you to slow down. Wait and retry later. |
| 403 or 404 errors | Instagram may have changed its internal API. The scripts will need an update. |
| Nothing happens after paste | Make sure you pressed **Enter**, and that you're on the **Console** tab. |
