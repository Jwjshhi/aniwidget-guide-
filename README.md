# AniWidget Setup Guide (with Widget-Not-Showing Fix)

A guide for setting up [AniWidget](https://aniwidget.s0n1c.ca) — a Discord profile widget that displays your AniList stats — including the extra steps needed when the widget doesn't appear on your profile after the official setup.

> Credit: original setup flow by s0n1c. This guide adds the troubleshooting steps for when the widget silently fails to appear after "Set Stats."

## Part 1: Official Setup

Since custom profile widgets are experimental, access is locked behind a Discord bot team. You can only be added to a team by a mutual on Discord.

1. Friend request the developer (s0n1c) on Discord.
2. Once added to the bot team, you'll get an email invite — accept it.
3. Go to https://aniwidget.s0n1c.ca
4. Log in twice:
   - 1st login: validates that you're within the Discord bot team.
   - 2nd login: connects the app to your Discord account (via OAuth, using the `sdk.social_layer` scope) so it can actually push widget data.
5. Connect your AniList account to AniWidget via the site.
6. Click **Set Stats**.
7. Go back to Discord and try adding the widget to your profile (may need a client restart to see it).

## Part 2: If the Widget Doesn't Show Up

If after step 6 you see a banner like *"The stats are live on Discord! Add to widgets list if you haven't yet"* but the widget never actually appears on your profile — even after checking Edit Profile → Profile Widgets → Add Widget on both desktop and web — this section is for you.

**Root cause:** Discord's widget system currently has two separate halves — (1) an app pushing data to your profile (which works fine, hence the "stats are live" message), and (2) Discord's client actually listing/rendering that widget as addable, which depends on account-level experiment rollout and isn't reliably exposed through the normal UI yet.

Also note: as of June 4, 2026, Discord restricted this so that **only the application owner or dev team members** can add a given widget to their own profile. Being on the AniWidget Discord bot team (Part 1, step 1–2) satisfies this requirement.

### Step-by-step fix

1. **Get the Application ID.**
   Discord Developer Portal → Applications → AniWidget → General Information → copy the number under "Application ID."

2. **Open Discord in a browser** at [discord.com/app](https://discord.com/app) (not the desktop app, not a modified client like Vesktop — use an unmodified browser session). Make sure you're logged in and can see your servers/DMs.

3. **Open dev tools console:** `Ctrl+Shift+I` → click the **Console** tab.
   If it warns you about pasting code, type `allow pasting` and press Enter.

4. **Paste and run this script**, replacing `YOUR_APPLICATION_ID_HERE` with the ID from step 1:

   ```js
   let _mods=webpackChunkdiscord_app.push([[Symbol()],{},e=>e.c]);webpackChunkdiscord_app.pop();
   let findByProps=(...e)=>{for(let t of Object.values(_mods))try{if(!t.exports||t.exports===window)continue;if(e.every(e=>t.exports?.[e]))return t.exports;for(let r in t.exports)if(e.every(e=>t.exports?.[r]?.[e])&&"IntlMessagesProxy"!==t.exports[r][Symbol.toStringTag])return t.exports[r]}catch{}};
   api = findByProps("Bo", "Cu").Bo
   async function addWidget(appId) {
     id = findByProps("getCurrentUser").getCurrentUser().id;
     current_widgets = (await api.get("/users/" + id + "/profile")).body.widgets
     if (current_widgets.map(x=>x.data?.application_id).includes(appId)) {return console.log("Already in your widgets — remove it via Discord client to re-add")}
     current_widgets.unshift({"data": {"type": "application","application_id": appId}})
     await api.put({url: "/users/@me/widgets",body:{widgets: current_widgets}})
   }
   addWidget("YOUR_APPLICATION_ID_HERE")
   ```

   This writes the widget directly into your profile's widget list via a raw API call — it bypasses the "Add Widget" picker menu entirely, which is what makes it work when the normal UI flow doesn't.

5. You should see a `"pending"` status or no error. That means it saved successfully.

6. **Reload the page** (`Ctrl+R`) — safe at this point since the widget is now saved server-side, not just sitting in browser memory.

7. Check your profile. If the widget still doesn't visually render, force the rendering experiment on with this script (run it the same way as step 4):

   ```js
   let _mods=webpackChunkdiscord_app.push([[Symbol()],{},e=>e.c]);webpackChunkdiscord_app.pop();
   let findByProps=(...e)=>{for(let t of Object.values(_mods))try{if(!t.exports||t.exports===window)continue;if(e.every(e=>t.exports?.[e]))return t.exports;for(let r in t.exports)if(e.every(e=>t.exports?.[r]?.[e])&&"IntlMessagesProxy"!==t.exports[r][Symbol.toStringTag])return t.exports[r]}catch{}};
   findByProps("getAll").getAll().find(e=>e.getName() === "2026-03-application-widget-v2-renderer").createOverride("2026-03-application-widget-v2-renderer", 1)
   ```

8. Reload once more. The widget should now be visible on your profile.

### Notes / Caveats

- This method writes the widget in via a side door, so it may **not** show up under Edit Profile → Profile Widgets management screen even though it's live on your profile. If you need to remove or reorder it later, just re-run a modified version of the script (e.g. an empty `widgets: []` array to clear everything, or reorder the array before the `unshift`) rather than expecting a toggle in that UI.
- You must be on the app's Discord dev team (or own the app) for the `api.put` write to actually persist — this is a Discord-side restriction added June 4, 2026.
- This relies on undocumented Discord internals (webpack module access, experiment overrides) that Discord can change at any time without notice. If this guide stops working, check for updated scripts from the Discord Previews community or the `#widget-faq` channels dedicated to this feature.
