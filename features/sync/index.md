---
layout: default
title: iCloud sync
description: How Horometer syncs between iPhone and Mac, and what the sync status means.
---

# iCloud sync

Horometer keeps your iPhone and Mac in step through **your own iCloud account**. There's
no Horometer account to create, and your data is stored in your private iCloud storage,
which only you can access. See the [privacy policy]({{ '/privacy/' | relative_url }}).

## Setting it up

There's nothing to set up in Horometer. On each device, sign in to iCloud with the **same Apple Account**, then install Horometer and open it.

## What syncs

**Synced:** clients, projects, time entries (with their notes, corrections and voids),
favourites, and a running timer.

**Billing settings, from version 1.0.3:** the **rounding increment**, **rounding method**
and **week start** sync too, so your iPhone and Mac always report the same hours. Change
one on either device and the other follows. When you first update, the first device to
open the new version shares its settings and your other devices adopt them, so check
your rounding afterwards. In earlier versions, set them on each device.

**Not synced:** the **theme** (so you can use Dark on your Mac and System on your
iPhone, say), and **Open Horometer when you log in** on Mac. See
[Settings]({{ '/features/settings/' | relative_url }}).

## Checking the sync status

Open **Settings**. The **iCloud** section shows what's happening:

| It says | Meaning |
|---|---|
| Syncing with iCloud, and *Last synced …* | All is well |
| Syncing… | Changes are going up or coming down right now |
| Waiting for the first sync… | A new device is downloading your data |
| Offline | Your changes are kept on the device and sync when you're back online |
| iCloud storage is full | Nothing more can upload. Free up iCloud storage to keep syncing |
| Can't reach iCloud right now | A temporary problem; it retries by itself |
| Not syncing — sign in to iCloud | Sign in under your device's Settings (System Settings on Mac) |
| This device only | iCloud isn't available, so data stays on this device |

## Timing

- Changes usually reach your other device within **seconds to a minute**.
- The **first sync** on a new device can take a few minutes. If you've used Horometer
  before, wait for your projects to appear rather than creating them again, or you'll end
  up with duplicates.

## One timer

Only one timer runs at a time across all your devices. Start it on one, and it shows as
running on the other, so you can start at your desk and stop from your phone.

## Without iCloud

Horometer works fully without iCloud, keeping everything on the device you're using. Sign
in to iCloud later and your data starts syncing.
