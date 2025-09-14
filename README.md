# Video Summarizer

A Streamlit-based web application for summarizing videos using AI models such as Google Generative AI and phidata. Upload a video, and the app will generate a concise summary for you.

## Features

- Upload video files for summarization
- Uses Google Generative AI and phidata for advanced summarization
- Simple, interactive Streamlit UI
- Supports multiple video formats

## Installation

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd "Gen AI/Video Summarizer"
   ```
2. Create and activate a virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate
   ```
3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

## Usage

1. Start the Streamlit app:
   ```powershell
   streamlit run app.py
   ```
2. Open the provided local URL in your browser.
3. Upload a video and get the summary.

## Requirements

- Python 3.10 or newer (recommended: 3.10 for maximum compatibility)
- See `requirements.txt` for all dependencies

## Project Structure

```
Video Summarizer/
├── app.py
├── requirements.txt
├── venv/
└── README.md
```

## Notes

- Ensure your virtual environment is activated before running or installing anything.
- If you add new dependencies, update `requirements.txt` with `pip freeze > requirements.txt`.

## License

MIT License

## Author

Md Faisal Quaiyum
