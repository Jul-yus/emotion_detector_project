"""
Flask server implementation for the Watson NLP Emotion Detection application.
This module defines routes for rendering the index page and handling
emotion analysis requests.
"""

from flask import Flask, render_template, request
from EmotionDetection.emotion_detection import emotion_detector

app = Flask("Emotion Detector")

@app.route("/emotionDetector")
def sent_analyzer():
    """
    Analyzes the input text for emotion content and returns a formatted response.
    """
    text_to_analyze = request.args.get('textToAnalyze')
    # Process text using the emotion detection package
    response = emotion_detector(text_to_analyze)
    # Handle empty/invalid inputs
    if response['dominant_emotion'] is None:
        return "Invalid text! Please try again"
    # Format response message
    return (
        f"For the given statement, the system response is 'anger': {response['anger']}, "
        f"'disgust': {response['disgust']}, 'fear': {response['fear']}, "
        f"'joy': {response['joy']} and 'sadness': {response['sadness']}. "
        f"The dominant emotion is {response['dominant_emotion']}."
    )

@app.route("/")
def render_index_page():
    """
    Renders the index HTML page for the user interface.
    """
    return render_template("index.html")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
