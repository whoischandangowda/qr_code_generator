# URL to QR Code Generator

This Node.js script takes a URL input from the user, saves it in a text file, and generates a QR code image.

## 📦 Features

- Accepts a URL from user input
- Saves the URL into `url.txt`
- Generates a QR code and saves it as `qr.png`

## 🛠 Installation

1. Clone or download this repository.
2. Navigate to the project directory in your terminal.
3. Install dependencies:

```bash
npm install
```

## 🚀 Usage

Run the script using:

```bash
node index.js
```

Then enter the URL when prompted.

### 🗂 Output

- `output/qr.png` – QR code image of the URL.
- `output/url.txt` – Plain text file containing the URL.

## 📦 Dependencies

- [qrcode](https://www.npmjs.com/package/qrcode)
- [qrcode](https://www.npmjs.com/package/qr-image)

## 📝 License

This project is licensed under the MIT License.
