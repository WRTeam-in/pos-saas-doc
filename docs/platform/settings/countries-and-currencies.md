---
title: Countries and currencies
description: Import countries from the built-in list, choose which countries and currencies businesses can pick, and edit currency symbols.
---

# Countries and currencies

Every country and currency dropdown in the system reads from two lists that you manage here once. All businesses share them.

| List | Where it is used |
|---|---|
| Countries | Sign-up business details, shop **Settings > Business**, customers and suppliers |
| Currencies | Shop **Settings > Money & tax**, the setup wizard, the platform **Default currency** and plan prices |

A fresh install starts with 9 countries (United States, United Kingdom, India, Canada, Australia, Germany, France, United Arab Emirates and Singapore) and every two-decimal currency (about 120), all switched on. You import more countries from the built-in list.

## Countries

**Where to find it:** sidebar, **Settings**, **Countries**. Needs `settings.manage`.

### Switch countries on or off

- Click **Turn on** or **Turn off** on a row.
- To change many at once, tick the rows (or the box in the header to tick every row shown), then click **Turn on** or **Turn off** above the table.
- Use the search box and the **All / On only / Off only** filter to find rows quickly.

A country that is off only leaves the dropdowns. Shops, customers and suppliers that already have it keep it, and it still shows when their form is opened. At least one country must stay on, because sign-up asks for one.

### Import countries

The system includes a list of all 250 countries. Countries are only added from this list.

1. Click **Import countries**.
2. Tick the countries you want. Use the search box to find them, and **Select all shown** to tick every country the search shows.
3. Click **Import selected**.

The new countries are switched on straight away. A country that is already in your list shows **Imported** and cannot be ticked, so nothing is imported twice.

### Rename or delete

- Click the pencil to rename a country, then **Save**.
- Click the bin to delete it. You can import it again later with its original name.
- A country used in any saved address cannot be deleted. Turn it off instead.

:::note For developers
The list is the file `database/data/countries.json`, with a `code` (ISO 3166) and `name` for each country. An update package can ship a newer file.
:::

## Currencies

**Where to find it:** sidebar, **Settings**, **Currencies**. Needs `settings.manage`.

Each row shows the currency code, its name, its symbol, how many shops use it and whether it is on. Badges mark the **Default** currency and currencies **Used by a plan**.

### Switch currencies on or off

Works the same as countries: **Turn on** or **Turn off** on a row, or tick several rows and use the buttons above the table.

These cannot be turned off:

- The platform **Default currency** (Settings > Defaults), because new businesses start in it.
- A currency that any plan is priced in.
- The last currency that is on.

A currency that is off only leaves the dropdowns. A shop already using it keeps it.

### Edit the name or symbol

1. Click the pencil on the row.
2. Change the **name** or **symbol** (up to 6 characters), then click **Save**.

The symbol is what fills in when a shop picks that currency, and what a new business starts with. Each shop can still type its own symbol in its settings.

### Why currencies cannot be typed in freely

The currency code is sent to Stripe, PayPal, Razorpay and Flutterwave. They only accept real 3-letter codes, so the list holds real codes only. A gateway that does not support a shop's currency is hidden at checkout.

Prices are always kept to 2 decimal places, so currencies with no decimals (such as JPY) or 3 decimals (such as KWD) are not in the list.
