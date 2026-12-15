# Orderat for Android

Download the Orderat delivery app for Android. Sellers send orders to their clients, and drivers pick them up, deliver
them and collect the cash.

## Download

**Latest version: 1.0.0**

[**⬇ Download Orderat 1.0.0 (49.7 MB)**](https://github.com/adnanAbdallah/delivery-releases/raw/main/orderat_1.0.0_12_14_26.apk)

Works on Android 7.0 and newer, on every phone type (64-bit, 32-bit and x86_64).

You can also use Orderat in your phone's browser with nothing to install, including chat:
<https://delivery-8nlw.onrender.com>

## How to install

1. Tap the download link above. If Chrome warns that the file can harm your device, tap **Download anyway**.
2. Open the downloaded file. If your phone asks, allow installing apps from this source.
3. Tap **Install**, then open the app.
4. Choose **Seller** or **Driver**, then tap **Continue with Google**. Your role is set the first time you sign in.

If the phone shows "Unsafe app blocked" or asks to scan the app, tap **Install anyway**. This happens with apps that
aren't installed from the Play Store.

## طريقة التثبيت

١. اضغط على رابط التحميل أعلاه. إذا ظهر تحذير من Chrome، اضغط **Download anyway**.
٢. افتح الملف بعد التحميل. إذا طلب الهاتف ذلك، اسمح بتثبيت التطبيقات من هذا المصدر.
٣. اضغط **Install** ثم افتح التطبيق.
٤. اختر **Seller** (بائع) أو **Driver** (سائق) ثم اضغط **Continue with Google**. يتم تحديد دورك عند أول تسجيل دخول.

## Releases

Files are named `orderat_<version>_<month>_<day>_<year>.apk`, after the version and the day it was built.

| Version | Built | Download | Android | Size |
| ------- | ----- | -------- | ------- | ---- |
| 1.1.0 (trial, phone sign-in) | 15 Dec 2026 | [orderat_1.1.0_12_15_26.apk](https://github.com/adnanAbdallah/delivery-releases/raw/main/orderat_1.1.0_12_15_26.apk) | 7.0 and newer | 49.7 MB |
| 1.0.0 | 14 Dec 2026 | [orderat_1.0.0_12_14_26.apk](https://github.com/adnanAbdallah/delivery-releases/raw/main/orderat_1.0.0_12_14_26.apk) | 7.0 and newer | 49.7 MB |

### 1.1.0 (15 Dec 2026), trial

A trial version for people **without a Google account**: it signs in with a **phone number only**.

**What's new**

- **Sign in with your phone number:** choose **Seller** or **Driver**, type your name and phone number (Lebanon +961
  by default), and tap **Continue**. The first time creates your account with that role; use the same number to open it
  again.
- No Google account needed. There's no code by SMS yet.

**Everything else** is the same as in 1.0.0 below. It installs over 1.0.0 as an update.

> Phone sign-in only works once it's switched on on the server. Until then, the app says "Phone sign-in isn't switched
> on on the server yet". Use 1.0.0 meanwhile.

### 1.0.0 (14 Dec 2026)

The first version of the app, with the core order flow.

**What's in it**

- **Sign-in:** choose Seller or Driver, then continue with Google.
- **Sellers:** the market's name on a sign, **New delivery** with a summary to confirm before sending, active orders and
  history, and cancelling an order while it waits for a driver. A reminder to finish the profile until the phone,
  market name and address are filled in.
- **Drivers:** new delivery requests with **Accept** and **Reject**, then **Picked up** and **Delivered and cash
  collected**, and **Cancel** to give an order back before pickup. Shows what to pay the seller, what to collect from
  the client and what the driver earns.
- **Admin:** orders by status, cancelling a taken order before pickup, reopening an order that drivers declined, and
  the list of drivers and sellers with their totals.
- **Market page:** the shop's photo, address, **Navigate** in Google Maps and **Call market**.
- **Account:** name, phone with a country picker (Lebanon +961 by default), market name and address for sellers, and
  log out.
- **Live updates:** order lists update by themselves when something changes, and pull down to refresh.
- Every action asks first, with **Confirm** and **Back**.

**Not in this version yet** (available on the website)

- Chat and voice messages
- Notifications when the app is closed
- Uploading a profile photo or a market photo
- The Activity tab, and the admin's detail pages for each driver and seller
