# AobaJigSol: Your Jigsaw Puzzle Companion
`Tagline: See the Solution, Piece by Piece.`

## 1. Vision & Goal
AobaJigSol aims to transform the physical jigsaw puzzle experience by leveraging mobile device cameras and advanced image analysis. The goal is to provide real-time, intelligent guidance to puzzlers, making complex puzzles more accessible and enjoyable. AobaJigSol will act as a helpful assistant, not a complete solver, preserving the challenge while offering strategic support.

## 2. Target Audience
* **Casual Puzzlers**: Enjoy the process but sometimes get stuck on challenging sections.

* **Challenge Seekers**: Individuals tackling large or difficult puzzles (1000+ pieces).

* **Families & Groups**: Puzzle together and want a collaborative, guided experience.

* **New Puzzlers**: Seeking a less intimidating and more rewarding entry into the hobby.

* **Tech Enthusiasts**: Anyone looking for a modern, tech-assisted approach to a classic pastime.

## 3. Key Features & Functionality
### 3.1. Onboarding & Initial Setup
* **Welcome Tour**: A brief, intuitive tutorial guiding first-time users through the app's core functionalities.

* **New Puzzle Creation**: A clear interface to initiate a new puzzle-solving session.

### 3.2. Puzzle Reference Capture
* **Box Image Capture**: Users will use the device's camera to take a clear, well-lit photo of the completed puzzle image, typically found on the puzzle box. The app will provide visual cues (e.g., an overlay rectangle) to help the user align the box image for optimal capture. Post-capture, the app will offer tools to crop and adjust the captured image to ensure it accurately represents the final puzzle.

* **Puzzle Piece Count Input**: The app will prompt the user to manually enter the total number of pieces in the physical jigsaw puzzle. This information is critical for the app to internally map the puzzle structure. (Future consideration: Explore AI-assisted estimation of piece count, but manual input is the primary method for accuracy.)

* **Digital Blueprint Creation**: Based on the captured reference image and piece count, the app will internally generate a "digital blueprint" of the completed puzzle, segmenting it into theoretical piece locations and their corresponding image content.

### 3.3. Piece Recognition & Guidance (Core Feature)
* **Live Camera Feed for Piece Scanning**: The app will activate the device's camera, displaying a live feed to the user. Users will be instructed to hold a single, unplaced physical puzzle piece in front of the camera, ensuring good lighting and a clear view of the piece's shape and image.

* **Automatic Piece Identification**: The app will analyze the live camera feed to automatically detect and identify the unique shape and image content of the presented puzzle piece. It will compare this identified piece against its internal digital blueprint of the complete puzzle.

* **Location Suggestion & Visual Overlay**: Upon successful identification, the app will highlight the most probable location(s) for that piece on the digital blueprint displayed on the screen. The app will provide a confidence level for each suggested location (e.g., "High Confidence," "Possible Match," "Uncertain"). (Future consideration: Utilize Augmented Reality to overlay the suggested piece location directly onto the physical puzzle board as seen through the camera.)

* **Orientation Guidance**: For identified pieces, the app will also suggest the correct rotation/orientation for the piece to fit into its designated spot.

* **Handling Uncertain Pieces**: If the app cannot confidently identify a piece or its location (e.g., due to plain colors, poor lighting, or complex patterns), it will:

* * Inform the user of the uncertainty.

* * Suggest placing the piece into a virtual "Uncertain Pieces" category for later review.

* * (Future consideration: Offer a "Scan Area" mode where the user scans a section of the incomplete puzzle, and the app suggests pieces that might fit there from the "Uncertain Pieces" pool.)

### 3.4. Puzzle Progress Tracking & Management
* **Interactive Digital Board**: The app will display a dynamic representation of the puzzle, showing which pieces have been identified and "virtually" placed, and which locations remain empty.

* **Mid-Game Progress Scan**: Users can take a picture of their partially assembled physical jigsaw puzzle at any point during their session. The app will process this image to update its internal digital blueprint, recognizing already placed pieces and updating the remaining empty slots, allowing for continued guidance based on the current physical state.

* **Piece Inventory**:

* * **Identified & Unplaced**: A virtual "tray" or "sorting area" where pieces that have been scanned and identified but not yet physically placed are stored within the app. Users can tap on these to re-examine their suggested locations.

* * **Uncertain Pieces**: A separate category for pieces the app couldn't confidently identify.

* **Save/Load Progress**: Users can save their puzzle progress at any time and resume later. This includes the state of the digital board and the categorized pieces.

### 3.5. Help & Hint System
**Basic Hints**:

* **Edge Piece Finder**: Ability to filter and highlight only edge pieces from the "Identified & Unplaced" inventory, or suggest scanning for them.

* **Corner Piece Finder**: Similar to edge pieces, for corner pieces.

**Targeted Hints**:

* "**Where does this go?**": If a user is holding a piece and is unsure, they can explicitly ask the app for its location.

* "**What piece goes here?**": Users can tap on an empty spot on the digital blueprint, and the app will suggest which piece from the "Identified & Unplaced" inventory (if any) belongs there.

### 3.6. User Interface & Experience (UI/UX) Principles
* **Intuitive & Clean Design**: Easy to navigate, with clear visual feedback and minimal clutter.

* **Responsive Layouts**: Optimized for both mobile phone and tablet screens, adapting gracefully to different orientations.

* **Visual Cues**: Use highlights, animations, and overlays to guide the user's attention.

* **Accessibility**: Consider features for users with varying visual or motor abilities (e.g., adjustable text size, high-contrast modes).

## 4. Non-Functional Requirements
**Performance**:

* **Real-time Recognition**: Piece identification should be as close to real-time as possible (ideally within 1-2 seconds per piece).

* **Smooth Camera Feed**: The camera preview should be fluid without significant lag.

* **Efficient Resource Usage**: Optimize for minimal battery drain and memory consumption, especially during active camera use and AI inference.

**Accuracy**:

* **High Identification Rate**: The app should accurately identify puzzle pieces and their orientation with a high success rate under various common lighting conditions.

* **Precise Location Suggestions**: Suggested locations should be accurate enough for the user to easily place the physical piece.

**Privacy**: All image processing and AI inference will occur on-device only. No image data will be uploaded to servers or shared externally.

**Offline Capability**: The core puzzle-solving functionality (reference image processing, piece recognition, guidance) must work entirely offline after the initial app download.

**Compatibility**: Support for a wide range of recent iOS and Android devices.

## 5. Future Considerations / Phased Approach
* **Multi-Puzzle Management**: Ability to manage multiple in-progress or completed puzzles.

* **Community Features**: (Optional, if privacy model allows) Sharing completed puzzles or statistics with friends.

* **Advanced Sorting**: Automated sorting suggestions for physical pieces into virtual "color piles" or "shape piles" based on initial scans of multiple pieces.

* **LiDAR Integration (iOS Pro Models)**: Leverage LiDAR for more accurate depth sensing and 3D mapping of the puzzle area, potentially improving piece placement accuracy.

* **Voice Commands**: Allow users to interact with the app using voice for hands-free operation.