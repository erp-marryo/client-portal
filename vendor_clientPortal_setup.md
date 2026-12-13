# Show client pages on your own website address

Your clients get links to three pages:

- **Client portal:** their bookings, payments, documents and schedule.
- **Mini-website:** your public business page.
- **Guest gallery:** where wedding guests see and share photos.

By default these links use the app's own web address. With this setup they use **your own domain** instead, for example:

```
https://clients.yourstudio.com/?slug=rahul-mehra-priya-arora-9448cc74&type=portal
```

The page looks and works exactly the same. Only the address changes to your brand.

It takes about 15–20 minutes, and you only do it once.

---

## What you need

| | |
|---|---|
| **A domain you own** | e.g. `yourstudio.com`, bought from GoDaddy, Hostinger, Namecheap or similar. You'll use a part of it such as `clients.yourstudio.com`. |
| **A free hosting account** | Netlify (easiest, no technical skills needed). Vercel or your existing website hosting also work. |
| **Owner/admin access to your workspace** | You need to be able to edit **Profile → Workspace**. |

You don't need any coding.

---

## Step 1: Download your page file

1. Open the app and go to **Profile → Workspace**.
2. Scroll to the **Contact & Links** section and find **Client portal prefix**.
3. Click **Download ss.html**. A small file called `ss.html` is saved to your computer.

> **Important:** download it from the **live app** you normally use, not from a test or local copy. The file remembers which app it was downloaded from. The note next to the button says *"already set to load pages from …"*. That address should be your live app's address, not `localhost`.

---

## Step 2: Prepare the file

1. Create a new folder on your computer, e.g. `client-pages`.
2. Move `ss.html` into it.
3. **Rename it to `index.html`.** This makes it the home page of your new address, so your links stay short.

The folder should now contain exactly one file:

```
client-pages/
└── index.html
```

---

## Step 3: Put the page online

Pick **one** of the options below.

### Option A: Netlify (recommended, drag and drop)

1. Go to **https://app.netlify.com/drop** and sign up for free (Google sign-in works).
2. Drag the **`client-pages` folder** onto the page.
3. After a few seconds you get an address like `https://glowing-otter-12ab34.netlify.app`. Your page is online.
4. Optional: rename it under **Site configuration → Change site name**, e.g. `yourstudio-clients.netlify.app`.

You can use the `.netlify.app` address right away, or connect your own domain in Step 4.

### Option B: Vercel

1. Sign up at **https://vercel.com**.
2. Upload the `client-pages` folder to a new GitHub repository, then **Add New → Project → Import** that repository.
3. Click **Deploy**. You get an address like `https://yourstudio-clients.vercel.app`.

### Option C: Your existing website hosting (cPanel, Hostinger, etc.)

1. Open your hosting **File Manager**.
2. Inside `public_html`, create a folder called `clients`.
3. Upload `index.html` into that folder.
4. Your page address is `https://yourstudio.com/clients`.

---

## Step 4: Connect your own domain (recommended)

A sub-address such as **`clients.yourstudio.com`** looks professional and doesn't affect your main website.

**On Netlify:** go to **Domain management → Add a domain**, type `clients.yourstudio.com` and follow the steps.
**On Vercel:** go to **Project → Settings → Domains → Add** and type `clients.yourstudio.com`.

The host then shows you **one DNS record** to add. It's usually a **CNAME** record:

| Type | Name / Host | Value / Points to |
|---|---|---|
| CNAME | `clients` | the value your host shows you (e.g. `yourstudio-clients.netlify.app`) |

1. Log in where you bought your domain (GoDaddy, Hostinger, Namecheap…).
2. Open **DNS settings / Manage DNS** and add that record.
3. Wait **10 minutes to a few hours** for it to start working.
4. Netlify and Vercel add the secure padlock (**https**) automatically once the domain is connected. Wait until `https://clients.yourstudio.com` opens without a warning before moving on.

If you used Option C, you can skip this step.

---

## Step 5: Tell the app your address

1. Go back to **Profile → Workspace → Contact & Links**.
2. Click **Edit**.
3. In **Client portal prefix**, enter the address of your page from Step 3 or 4, exactly as it opens in the browser:

   | If you used… | Enter |
   |---|---|
   | Your own domain | `https://clients.yourstudio.com` |
   | Netlify address only | `https://yourstudio-clients.netlify.app` |
   | Vercel address only | `https://yourstudio-clients.vercel.app` |
   | Existing hosting (Option C) | `https://yourstudio.com/clients` |
   | Kept the name `ss.html` instead of renaming it | add it at the end: `https://clients.yourstudio.com/ss.html` |

4. Check the preview line under the field. It shows how your links will look.
5. Click **Save**.

Rules for the address:
- It must start with **https://**.
- Enter the address only. Don't add `?`, `#`, or a client's name. The app adds each client's details automatically.
- Use the **exact** address people will visit. If your page opens as `https://www.…`, enter it with `www.`. If not, enter it without.

---

## Step 6: Test it

1. Open any client in the app and click **View** (or **Preview**) on their **Client portal**.
2. A new tab should open on **your** address, e.g.
   `https://clients.yourstudio.com/?slug=rahul-mehra-priya-arora-9448cc74&type=portal`
3. The client's portal should appear, with your domain in the address bar.
4. Also try a **mini-website** link and a **guest gallery** link.

You're done. From now on, every portal, mini-website and gallery link you **copy, share, send on WhatsApp or print as a QR code** uses your address.

---

## Good to know

- **Links you already sent still work.** Links shared before this setup keep opening on the app's own address.
- **Think before changing your address later.** If you change the prefix or remove your page, links already shared with your address stop working. Pick an address you'll keep.
- **Enquiry form, album and availability links** still use the app's address. Only the client portal, mini-website and guest gallery use your domain.
- **Visitor stats stay correct.** Visits through your address are counted in **Marketing & Analytics → Insights**, including where visitors came from (Instagram, Google…).
- **One file is all you host.** You never need to update it when you add new clients. Each link carries the client's details.

---

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| **"This site can't be reached"** or **"refused to connect"** | Nothing is online at that address yet. | Open the address you saved on its own. If it doesn't load, finish Step 3, or wait for the DNS from Step 4 to start working. Check for spelling mistakes in the prefix. |
| **A blank white page** on your address | Your page loaded, but it isn't allowed to show the client page. The address in the app doesn't exactly match the one in the browser. | Compare the address bar with your saved prefix: `www.` vs no `www.`, `https` vs `http`, or a different spelling. Make them identical and **Save** again. |
| **"This link is incomplete. Please check the link you were sent."** | The link is missing the client's details. | Copy the link again from the app instead of typing it. |
| **The page shows the wrong business or an error inside the frame** | The file was downloaded from a test copy of the app. | Download **ss.html** again from the live app (Step 1) and upload it again (Steps 2–3). |
| **"Use an https:// address…"** when saving | The address starts with `http://`. | Wait for the padlock (https) on your domain, then save it with `https://`. |
| **Links still open on the app's address** | The prefix isn't saved, or the app page is old. | Check that the prefix shows under **Contact & Links**, then refresh the app (Ctrl/Cmd + R). |

Still stuck? Send your support contact these three things:
- the prefix you saved,
- a link that doesn't work,
- a screenshot of what you see.
