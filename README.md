# 🃏 MTG Card Price Lookup

![Demo](assets/demo.gif)

Recognize **Magic: The Gathering** cards in video using OpenCV and OCR, and automatically look up their price in euros through the [Scryfall API](https://scryfall.com/docs/api).

The program detects the card in each frame, straightens it, reads its name with Tesseract, and fuzzy-matches it against the cards of a previously downloaded set. It can either show the result live over the video or stop as soon as a card is recognized and return its name and price.

```
¡Vídeo cerrado con éxito tras detección!
Nombre de la carta guardado: Maralen, Fae Ascendant
Precio guardado: 1.31
```

---

## ✨ Features

- **Set download from Scryfall**: fetches every card in a set (handling API pagination) and saves an optimized JSON with name, normalized name, set code and EUR price.
- **Highest price per card**: when a card has several printings, the highest price (regular or foil) is kept.
- **Card detection** using automatic Canny thresholds (computed from the median), dilation and 4-vertex contour search.
- **Perspective correction** to get a front-facing image of the card (500×700 px).
- **Title OCR** with Tesseract (`--psm 7`, single line, character whitelist).
- **Fuzzy matching** with [RapidFuzz](https://github.com/rapidfuzz/RapidFuzz) to tolerate OCR errors (similarity threshold > 75).
- **Two modes**:
  - **Live mode**: draws the card name and price over the video in real time.
  - **Single detection mode**: stops the video on the first recognized card and stores its name and price in variables.

---

## 🧠 How it works

```
Frame
   │
   ▼
Gaussian blur → Grayscale → Canny (auto threshold) → Dilation
   │
   ▼
External contours → filter by area (> 20,000 px) and 4 vertices
   │
   ▼
Perspective transform (500×700)
   │
   ▼
Title crop → OCR (Tesseract) → text normalization
   │
   ▼
RapidFuzz against the set JSON → name + EUR price
   │
   ├──► Live mode: text drawn over the video
   └──► Single detection mode: stop and return (name, price)
```

---

## 📁 Project structure

```
.
├── mtg_vision_lab.ipynb   # Main notebook
├── ecl_cards.json                        # Card data for the ECL set (generated)
├── maralen2.mp4                          # Sample video
└── README.md
```

---

## 📦 Requirements

- Python 3.12
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed on your system
- Python libraries:

```bash
pip install opencv-python pytesseract numpy requests rapidfuzz
```

> The notebook also imports `easygui`, `beautifulsoup4` and `difflib`, but they are not used in the current version.

---

## ⚙️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux / macOS
   source .venv/bin/activate
   ```

3. Install the dependencies (see above).

4. Set the Tesseract path in the notebook if it differs from the default:

   ```python
   pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
   ```

   On Linux/macOS it is usually enough to have it on your `PATH`, and you can remove this line.

---

## 🚀 Usage

1. Open `mtg_yolo_recognition_training.ipynb` in Jupyter or VS Code.

2. Download the set you want to recognize using its Scryfall code (skip this if `ecl_cards.json` is already in the repo and you want to use ECL):

   ```python
   download_set_cards("ECL")   # creates ecl_cards.json
   ```

3. Change `JSON_PATH` if you use a different set:

   ```python
   JSON_PATH = "ecl_cards.json"
   ```

4. Choose your video source. Use the included sample video, your own video, or your webcam:

   ```python
   cap = cv2.VideoCapture("maralen2.mp4")  # video file
   cap = cv2.VideoCapture(0)               # webcam
   ```

5. Run one of the two modes:

   - **"Detección de nombre y precio"** (live mode): shows the video with the recognized card name and price drawn on top. Press **`q`** to close the window.
   - **"Salida nombre y precio"** (single detection mode): plays the video until a card is recognized, then closes it and prints the result. The values remain available in `carta_encontrada` and `precio_encontrado` for later use.

---

## 🗂️ Generated JSON format

```json
[
    {
        "name": "Maralen, Fae Ascendant",
        "normalized_name": "maralen fae ascendant",
        "set": "ECL",
        "price_eur": 1.31
    }
]
```

---

## 🔧 Tunable parameters

| Parameter | Location | Current value | Effect |
|---|---|---|---|
| `areaMin` | `getContours` / `getContoursOutput` | `20000` | Minimum area for a contour to count as a card |
| `sigma` | main loop | `0.33` | Width of the automatic Canny thresholds |
| Title crop | `getPrice` | 4–12% height, 7–80% width | Region of the card sent to OCR |
| Similarity threshold | `getPrice` | `75` | Minimum RapidFuzz score to accept a match |

---

## ⚠️ Known limitations

- Only recognizes cards from the set loaded in the JSON.
- Designed for English cards (names come from Scryfall in English).
- Sensitive to lighting, glare (especially on foils) and low-contrast backgrounds.
- Works best with one card in frame on a plain, contrasting background.
- Prices reflect the moment of download; re-run `download_set_cards` to update them.
- Cards with no EUR price on Scryfall show as `0.0`.

---

## 🛣️ Possible improvements

- Replace contour-based detection with a **YOLO** model trained to detect cards.
- Load several sets at once.
- Show the set symbol or the official card image.
- Export a list of recognized cards with their total value.

---

## 🙏 Credits

- Card data and prices: [Scryfall API](https://scryfall.com/docs/api)
- Magic: The Gathering is a trademark of Wizards of the Coast. This project is not affiliated with or endorsed by Wizards of the Coast or Scryfall.
