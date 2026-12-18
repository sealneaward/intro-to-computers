# Student Guide: Setting Up MFA with Google Authenticator

This guide walks you through setting up Multi-Factor Authentication (MFA) for your Loyalist College Microsoft 365 account using **Google Authenticator**, including how to create a Google account with your college email (if you don't already have one) and back up your codes so you don't lose access if you change phones.

## Part 1: Create a Google Account Using Your College Email (Optional)

If you already have a personal Google account, you can skip directly to **Part 2**. If you do not have a Google account, you can create one using your existing `@loyalistcollege.com` email address:

1. Open a web browser and go to the [Google Account Sign-Up page](https://accounts.google.com/signup).

2. Enter your **First name** and **Last name** (for example, `Neil` and `Seward`), then click **Next**.

3. Enter your **Date of birth** and **Gender**, then click **Next**.

4. On the screen that asks you to choose a Gmail address, click **Use your existing email** (usually located below the suggested email options).

   * *Note: This allows you to create a Google account without creating a new `@gmail.com` inbox.*

5. Enter your full **`@loyalistcollege.com`** email address (for example, `nseward@loyalistcollege.com`) and click **Next**.

6. Check your Loyalist College email inbox for a verification email from Google, copy the **6-digit verification code**, enter it into the sign-up page, and click **Next**.

7. Create a **strong, unique password** for your Google account (it is recommended to not reuse your myLoyalist password) and click **Next**.

8. Follow the remaining prompts to add a recovery phone number (recommended) and accept Google's **Privacy and Terms**.

## Part 2: Install Google Authenticator & Enable Cloud Backup

Before connecting your college account, install the app and make sure your codes are safely backed up.

1. Download **Google Authenticator** on your mobile device:

   * **iPhone / iPad:** Open the Apple App Store and search for *Google Authenticator*.

   * **Android:** Open the Google Play Store and search for *Google Authenticator*.

2. Open the app and tap **Get started**.

3. Sign in with your **personal Google account** or the **Google account you created with your `@loyalistcollege.com` email** in Part 1.

   * *Note: Do not skip sign-in if you want cloud backup enabled.*

4. Confirm cloud sync is active by checking the top-right corner of the app:

   * Tap your **profile picture** or the **cloud icon**.

   * You should see a green checkmark next to the cloud icon indicating **"Saved to your Google Account"**.

> **Why this matters:** With Google Account sync enabled, if you lose, break, or upgrade your phone, you can simply install Google Authenticator on your new device, sign in to the same Google account, and all your verification codes will reappear automatically.

![mfa-backup](../images/backup.jpg)

## Part 3: Access Microsoft Security Info from myLoyalist

For the easiest setup, complete this section on a **laptop or desktop computer** while keeping your phone in hand.

1. Open your web browser and go to the myLoyalist portal:
   <https://azureloyalistcollege.sharepoint.com/sites/myLoyalist/SitePages/myApps.aspx>

2. Sign in with your Loyalist College student email and password if prompted.

3. Click your **profile icon / initials** in the top-right corner of the page, then select **View account** (or go directly to the Security Info page below).

4. Navigate to the Microsoft Security Info page:
   <https://mysignins.microsoft.com/security-info>

![microsoft-sign-in-methods](../images/loyalist-microsoft-sign-in-methods.PNG)

## Part 4: Add Google Authenticator as a TOTP Method

By default, Microsoft encourages using the Microsoft Authenticator app, so you will need to tell it you want to use a **different authenticator app**.

1. On the **Security info** page, click **+ Add sign-in method**.

2. In the drop-down menu, select **Authenticator app** and click **Add**.

3. A window will appear prompting you to get the Microsoft Authenticator app. Click the link at the bottom that says **I want to use a different authenticator app**.

4. Click **Next** on the "Set up your account" screen.

5. A **QR code** will now appear on your computer screen. Leave this screen open and proceed to the next section to scan the code.

## Part 5: Scan the QR Code & Verify

1. Open **Google Authenticator** on your phone.

2. Tap the **+ (Plus)** button in the bottom-right corner.

3. Select **Scan a QR code**.

   * *If asked for camera permission, tap **Allow**.*

4. Point your phone's camera at the QR code on your computer screen.

5. Google Authenticator will automatically add a new entry for your Loyalist College Microsoft account and start displaying a rotating **6-digit code**.

6. Back on your computer, click **Next**.

7. Enter the current **6-digit code** shown in Google Authenticator into the prompt on your computer screen.

8. Click **Next** (or **Done**).

You should now see **Authenticator app** listed as a registered sign-in method on your Microsoft Security Info page.

## Part 6: Confirm Your Default Sign-In Method (Optional)

If you have another method already set up (like SMS text messages), you can set the Authenticator app as your default:

1. On the [Security info](https://mysignins.microsoft.com/security-info) page, find **Default sign-in method** near the top and click **Change**.

2. Select **App based authentication or hardware token - code**.

3. Click **Confirm**.

## Part 7: Sign Out and Test Your TOTP MFA Code

To make sure your new MFA setup works properly—and to prepare for your live demonstration—sign out of myLoyalist and sign back in using Google Authenticator:

1. Go back to the myLoyalist portal:
   <https://azureloyalistcollege.sharepoint.com/sites/myLoyalist/SitePages/myApps.aspx>

2. Click your **profile icon / initials** in the top-right corner of the page and select **Sign out**.

   * *Tip: Close the browser tab or open an **Incognito / Private** window to ensure your session is completely cleared before testing.*

3. Open <https://azureloyalistcollege.sharepoint.com/sites/myLoyalist/SitePages/myApps.aspx> again.

4. Enter your **`@loyalistcollege.com`** email address and click **Next**, then enter your password and click **Sign in**.

5. When prompted for your verification code:

   * Open **Google Authenticator** on your phone and find your Loyalist College entry.

   * Enter the current **6-digit code** into the Microsoft prompt and click **Verify**.

   * *Note: If Microsoft prompts you with a different MFA method (such as SMS or Microsoft Authenticator), click **I can't use my Microsoft Authenticator app right now** or **Sign in another way**, and select **Use a verification code**. This can be changed so Google Authenticator is the default MFA device by following Part 6.*

![loyalist-mfa-sign-in](../images/loyalist-mfa-sign-in.PNG)

6. Confirm that you are successfully signed in and can see your **myLoyalist** apps dashboard.

## Troubleshooting & Tips

* **Time Sync Issues:** TOTP (Time-based One-Time Password) codes rely on your phone's clock being accurate. Make sure your phone's **Date & Time** settings are set to **Set Automatically**.

* **Code Expired:** Each code refreshes every 30 seconds. If the circle timer next to your code is almost empty, wait for the next 6-digit code before typing it in.

* **Setting Up on a Phone Only:** If you don't have a computer nearby, select **Can't scan image?** on the Microsoft QR code screen to copy the Secret Key, then open Google Authenticator → **+** → **Enter a setup key**, and paste it in.

* **Keep a Backup Method:** Consider also adding a phone number (SMS) in the Security Info portal as a secondary backup in case your primary device is unavailable.

## Troubleshooting & Tips

* **Time Sync Issues:** TOTP (Time-based One-Time Password) codes rely on your phone's clock being accurate. Make sure your phone's **Date & Time** settings are set to **Set Automatically**.

* **Code Expired:** Each code refreshes every 30 seconds. If the circle timer next to your code is almost empty, wait for the next 6-digit code before typing it in.

* **Setting Up on a Phone Only:** If you don't have a computer nearby, select **Can't scan image?** on the Microsoft QR code screen to copy the Secret Key, then open Google Authenticator → **+** → **Enter a setup key**, and paste it in.

* **Keep a Backup Method:** Consider also adding a phone number (SMS) in the Security Info portal as a secondary backup in case your primary device is unavailable.

## Assignment Marking Rubric

| Criterion | Weight | Description / Expectations |
| :--- | :---: | :--- |
| **Google Account Browser Sign-In** | **50%** | Demonstrate that you are successfully signed in to your Google account in a web browser (personal or `@loyalistcollege.com`). |
| **TOTP MFA Setup & Backup** | **25%** | Demonstrate that TOTP MFA is configured in Google Authenticator and your codes are backed up to your Google account on your phone (green checkmark cloud icon). |
| **myLoyalist MFA Sign-In Demo** | **25%** | Demonstrate a live sign-in to the myLoyalist portal using a 6-digit TOTP MFA code from Google Authenticator to the professor. |
| **Total** | **100%** | |