# Real-time Sound Classifier

This project is a web-based application that detects and visualizes ambient sounds in real-time using **TensorFlow.js**. It identifies the main sounds and gives immediate visual feedback through a dynamic spectrum interface.

**No installation required. You can try it directly in your browser.**

## Live Demo

👉 **[Launch App](https://gangangooo.github.io/sound-alarm/)**  
*(Click the link above to run the application)*

## Key Features

* **Web-Based & Lightweight:** Runs entirely in the browser with TensorFlow.js, without needing a backend server.
* **Real-time Visualization:** Shows confidence scores for each sound class with dynamic spectrum bars.
* **Dominant Sound Highlight:** Automatically detects the loudest sound and highlights it with a **Red Theme** for clear visual alerts.
* **Cross-Platform:** Works on both desktop and mobile browsers.

## How to Use

1. Click the **[Launch App]** link above.
2. When prompted, **Allow** microphone access.
3. Click the **[▶ Start Listening]** (감지 시작) button.
4. The bars will respond to ambient sounds in real-time.

## Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
* **ML Engine:** [TensorFlow.js](https://www.tensorflow.org/js)
* **Model Training:** [Google Teachable Machine](https://teachablemachine.withgoogle.com/)

## File Structure

```bash
📦 Repo-Name
 ┣ 📜 index.html        # Main entry point (UI & Logic)
 ┣ 📜 model.json        # Pre-trained model structure
 ┗ 📜 metadata.json     # Class labels and metadata
