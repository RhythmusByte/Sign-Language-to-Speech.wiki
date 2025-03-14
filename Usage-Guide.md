After installation, follow these steps to operate the system:

1. **Launch the Application:**  
   Run `Application.py` to initialize the webcam and load the CNN model.

2. **Gesture Detection:**  
   The application captures real-time video. The hand detection module identifies the region of interest and processes the image.

3. **Classification and Output:**  
   - **Text Conversion:** Recognized gestures are converted into text and displayed on the UI.
   - **Speech Output:** The text is converted into speech through the TTS engine.

4. **User Interaction:**  
   - **Suggestions and Corrections:** The system provides word suggestions based on partial inputs.
   - **Control Functions:** Buttons allow users to speak the recognized sentence or clear the current input.