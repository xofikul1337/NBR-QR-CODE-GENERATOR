# QR Code Generator

A simple browser-based QR Code generator. Enter the details (Taxpayer's Name, DOB,
Father's Name, TIN, Date, Zone, Circle), click **Generate**, and download the result
as a PNG image — with an **NBR** logo placed in the centre of the code.

## Usage

1. Open `index.html` in any browser (Chrome / Edge).
2. Fill in the fields on the left.
3. Click **Generate QR Code**.
4. Click **Download PNG** to save the image.

## Features

- Centre logo (NBR) drawn automatically on the QR code
- Selectable image size (300px – 1024px)
- Selectable error-correction level (default **H**, so the logo doesn't break scanning)
- Empty fields are skipped
- Live data preview of exactly what the QR encodes

> Note: Requires an internet connection on first load (QR library loads from a CDN).
