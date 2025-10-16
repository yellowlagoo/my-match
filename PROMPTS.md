# Development Prompts

## Week 1: Flask API Setup
### Project Context

I'm building a makeup look recreation tool that helps users find appropriate
 makeup shades for their skin tone. The system analyzes a reference makeup 
look (from a photo) and a user's selfie, then recommends products that will 
recreate the look appropriately for the user's skin tone.

This is a learning project focused on computer vision. The architecture is:
- **Backend**: Python Flask API that handles image processing and color 
analysis
- **Mobile**: React Native app for user interaction
- **Current Phase**: Setting up the basic Flask API structure (Week 1)

The backend will eventually:
1. Receive two images (user selfie + reference makeup look)
2. Detect faces and extract lip regions using MediaPipe
3. Analyze colors and skin tones
4. Match colors to a product database
5. Return personalized product recommendations

For now, I just need the basic Flask API skeleton with placeholder 
functions.

---

##### Task: Generate Basic Flask API Structure

I need you to generate a basic Flask API structure for this makeup analysis 
application. This is a learning project, so I need clear, well-commented 
code that follows best practices.

**Note: I have already created requirements.txt with my dependencies, so DO 
NOT generate or modify that file.**

###### Requirements:

###### Flask Backend Structure
Create the following files in the backend/ directory:

1. **app.py** - Main Flask application file
   - Import Flask and necessary libraries (flask, flask_cors)
   - Initialize Flask app with CORS enabled
   - Create a health check endpoint: GET /health that returns {"status": 
"ok"}
   - Create a placeholder analyze endpoint: POST /analyze that accepts TWO 
image files:
     - "selfie" - the user's photo
     - "reference_look" - the makeup look to recreate
   - For now, the /analyze endpoint should return a mock response like:
```json
     {
       "status": "success",
       "message": "Images received successfully",
       "selfie_received": true,
       "reference_look_received": true
     }
```
   - Include proper error handling with try-except blocks
   - Handle cases where images are missing or invalid
   - Set debug=True for development
   - Run on port 5000

2. **cv_processing/__init__.py** - Empty file to make it a Python package

3. **cv_processing/face_detection.py**
   - Create a placeholder function: `detect_face_landmarks(image_path: str) 
-> None`
   - Function should have a docstring explaining: "Detects face landmarks 
using MediaPipe. Will return landmark coordinates for face, lips, and other 
features."
   - For now, return None with a TODO comment: "# TODO: Implement MediaPipe 
face detection"
   - Include type hints using typing module

4. **cv_processing/color_analysis.py**
   - Create two placeholder functions:
     - `extract_dominant_colors(lip_pixels: np.ndarray, n_colors: int = 3) 
-> None`
       - Docstring: "Extracts the N most dominant colors from lip region 
using k-means clustering"
     - `analyze_skin_tone(face_region: np.ndarray) -> None`
       - Docstring: "Analyzes skin tone, undertone (warm/cool/neutral), and 
returns RGB values"
   - Each function should have type hints (import numpy as np for type 
hints)
   - For now, return None with TODO comments
   - Add a module-level docstring explaining what this module will do

#### Constraints:
- DO NOT create or modify requirements.txt - it already exists
- DO NOT implement complex logic yet - just structure and placeholders
- DO NOT use deprecated Flask syntax (use current Flask 3.0 patterns)
- Include detailed comments explaining what each section does and WHY
- Use proper Python naming conventions (snake_case for functions/variables)
- All functions must have type hints and comprehensive docstrings (Google 
style or NumPy style)
- Follow PEP 8 style guidelines
- Import statements should be organized: standard library, third-party, 
local imports

#### Expected File Structure:
```
backend/
├── app.py
├── requirements.txt  (already exists - do not modify)
└── cv_processing/
    ├── __init__.py
    ├── face_detection.py
    └── color_analysis.py
```

#### Output Format:
For each file, provide:
1. The complete file path as a header (e.g., "### backend/app.py")
2. The full code content in a code block
3. A brief explanation of what the file does and key design decisions

After all files, provide:
1. Step-by-step instructions for running the Flask app (assume virtual 
environment is already activated)
2. Example curl commands to test BOTH endpoints:
   - Testing /health endpoint
   - Testing /analyze endpoint with two image files
3. What the expected responses should be for each test

Do not include any additional files, utilities, configurations, or features 
beyond what is specified. Keep it minimal and clear for learning purposes.

## Output Received:
 Claude Code generated a complete Flask API skeleton with 4 files:
1. backend/app.py (142 lines)

Two API endpoints:

GET /health - Simple status check (returns {"status": "ok"})
POST /analyze - Accepts two images: "selfie" and "reference_look"


Features:

Validates both image files are present and not empty
Returns detailed error messages (400 status) if files missing
Mock success response shows both images received
CORS enabled for React Native frontend
Comprehensive error handling with try-catch blocks
TODO comments outlining future implementation pipeline



2. backend/cv_processing/init.py (11 lines)

Makes cv_processing a proper Python package
Contains module-level documentation

3. backend/cv_processing/face_detection.py (78 lines)

Placeholder function: detect_face_landmarks(image_path: str) -> None
Documentation includes:

What it will do: Use MediaPipe Face Mesh (468 landmarks)
Which landmarks matter for lips and face regions
Step-by-step TODO for future implementation
Usage examples and expected return format


Currently: Returns None with TODO comment

4. backend/cv_processing/color_analysis.py (154 lines)

Two placeholder functions:

extract_dominant_colors(lip_pixels, n_colors=3) - Will use k-means clustering
analyze_skin_tone(face_region) - Will detect undertones (warm/cool/neutral)


Documentation includes:

Color space explanations (RGB, HSV, LAB)
Algorithms to implement (ITA° formula for skin classification)
Cultural sensitivity notes
Future return data structures


Currently: Both return None with TODO comments

How to Use It
Run the server:
bashcd makeup-analyzer/backend
source venv/bin/activate
python app.py
# Server starts on http://localhost:5000
Test it:
bash# Test health check
curl http://localhost:5000/health
# Returns: {"status": "ok"}

# Test analyze endpoint (need actual image files)
curl -X POST http://localhost:5000/analyze \
  -F "selfie=@test_selfie.jpg" \
  -F "reference_look=@test_look.jpg"
# Returns: {"status": "success", "selfie_received": true, "reference_look_received": true}