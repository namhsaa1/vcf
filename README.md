# vcf
contact card or something
DIY NFC Digital Business Card 

Make a physical NFC business card that pops open a native Add Contact card on both iPhone and Android—with zero monthly fees, no third-party app lock-in, and support for contact photos and unlimited fields.

 Why Host a `.vcf` Instead of Writing Raw Contact Data?
* iPhones ignore raw offline vCard NFC records during background scans, but they do automatically read `URL / URI` records and open `.vcf` links straight into the native Apple Contacts sheet.
* 504-byte tag limits disappear: A URL takes ~50 bytes, leaving unlimited room on your hosted `.vcf` for a high-res photo, multiple numbers, socials, and notes.
* Editable anytime: Update your phone number, email, or photo by replacing the `.vcf` file in GitHub—no need to rewrite your physical NFC card.

 What You Need
* 1x Blank NFC Tag/Card (NTAG213, NTAG215, or NTAG216 — avoid metal surfaces when writing)
* A smartphone with NFC (iPhone or Android) + the free NFC Tools app
* A free GitHub account

 Step 1: Export Your Contact Card (`.vcf`)
1. Open the Contacts app on your Mac, iPhone, or Android.
2. Create or edit your own contact card (add your name, phone, email, website, and contact photo).
3. Export or share the contact as a `.vcf` (vCard) file.
4. Rename the file to something short without spaces, like `card.vcf`.
   > Privacy Tip: Open `card.vcf` in any text editor before uploading and delete any private fields you don't want public (like your home street address).

 Step 2: Host Your `.vcf` for Free on GitHub Pages
1. Create a new Public repository on GitHub (e.g., `contact-card`).
2. Click Add file → Upload files, drag in your `card.vcf`, and click Commit changes.
3. Go to Settings → Pages (in the left sidebar).
4. Under Build and deployment → Branch, select `main` and `/ (root)`, then click Save.
5. Wait ~60 seconds. Your direct contact link is now live at:
   https://<your-username>.github.io/<repo-name>/card.vcf

Step 3: Write the Link to Your Physical NFC Card
1. Open NFC Tools on your phone.
2. Go to Write → Add a record → URL / URI.
3. Paste your live GitHub Pages `.vcf` URL and tap OK.
4. Tap Write and hold your blank NFC card steady against the back of your phone until you get the confirmation buzz.
