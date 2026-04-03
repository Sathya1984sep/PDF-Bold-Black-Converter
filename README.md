# PDF-Bold-Black-Converter
​"I have generated the following code using Google Gemini based on specific prompts."
This Python utility converts standard PDF pages into high-contrast, bold-black versions. By rasterizing pages and applying morphological erosion via OpenCV, it effectively thickens text and lines—making it ideal for improving the readability of faint scans or preparing documents for high-speed printing.
​High-Resolution Processing: Renders PDF pages at 300 DPI for crisp output.
​Binarization: Converts pages to strict black-and-white to remove background noise and gray tints.
​Text Thickening: Uses OpenCV's erode function to "bolden" characters and thin lines.
​Interactive CLI: A simple chatbot-style interface to handle file paths and naming.
Before running the script, ensure you have Python installed along with the following libraries:
pip install pymupdf opencv-python numpy Pillow
