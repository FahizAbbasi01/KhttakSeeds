# Khattak Seeds website

Website and 2026-27 price list for Khattak Seeds Company Pvt. Ltd., Akora Khattak, Nowshera, Pakistan.

Customers tap a crop, add the packs they want and send the order on WhatsApp. The page works in English and Urdu. It takes no payment.

## Open it

Open `index.html` in a browser. There is nothing to install or build.

## Put it online with GitHub Pages

1. In this repository, open **Settings**, then **Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose the **main** branch and the **/ (root)** folder, then press **Save**.

The site address appears on that same page after a few minutes.

## Change a price

Open `index.html` and search for `const crops=`. Each pack is one entry:

```js
['Kaptan F1','Hybrid','5,000 seeds',8000,'کپتان F1','ہائی بریڈ']
```

The order is: name, note, pack size, price in rupees, Urdu name, Urdu note. Change the number and save.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: text, design and code |
| `seeds.jpg` | Main photo |
| `melon.jpg`, `tomato.jpg` and the other crop photos | One photo for each crop |
| `qr-jahanzeb.svg`, `qr-muzammil.svg` | QR codes that save each contact |

## Photos

`seeds.jpg` and `chilli.jpg` come from the [WordPress Photo Directory](https://wordpress.org/photos/) under the CC0 licence, which allows free commercial use. The other crop photos were supplied by the company.
