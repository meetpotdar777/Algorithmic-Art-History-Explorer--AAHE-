I'll create a comprehensive README file for the **Algorithmic Art History Explorer (AAHE)**, which you just designed using HTML, CSS, and JavaScript. This purely front-end application has a unique concept that warrants a clear, engaging README.

-----

# 🎨 Algorithmic Art History Explorer (AAHE)

## 🌟 Overview

The **Algorithmic Art History Explorer (AAHE)** is a unique, purely front-end web application that transforms the study of art history from passive viewing to active, **procedural experimentation**. Instead of just displaying static artworks, AAHE allows users to deconstruct, compare, and blend the core **algorithmic rules** that define historical art styles.

Users can manipulate style parameters like *fragmentation*, *brush size*, and *color variance* in real-time to generate unique art pieces and visually understand the foundational principles behind movements like Impressionism, Cubism, and Pointillism.

## ✨ Unique Features

  * **Style Abstraction & Parameterization Engine (SAPE):** A collection of JavaScript functions that represent the "rules" of different art movements, generating artwork based on tunable parameters rather than loading pre-made images.
  * **Generative Blending Interface:** Allows users to select two distinct art styles and set a **blend factor** (0-100%). The application interpolates between the styles' core parameters to create a real-time, hybrid artwork, visualizing the transition between epochs and techniques.
  * **Real-time Parameter Tuners:** Sliders linked to variables like *Fragmentation Level* and *Dot Density* instantly update the generated art on the Canvas, providing immediate, tangible feedback on the impact of stylistic choices.
  * **Cognitive Art History:** Provides contextual overlays explaining the historical background and the specific algorithmic principles being demonstrated by the current style or blend.

## 🛠️ Technology Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Structure** | HTML5 | Defines the main canvas, parameter sliders, and control panels. |
| **Styling** | CSS3 | Creates an intuitive and visually clean user interface. |
| **Core Logic** | Vanilla JavaScript | Handles all text analysis, parameter management, and user interactions. |
| **Visualization** | Canvas API | The primary drawing surface for all procedural art generation. |

## 🚀 Getting Started

Since the AAHE is a **purely front-end application** (no server or backend dependencies), getting started is incredibly simple.

### Prerequisites

You only need a modern web browser (Chrome, Firefox, Safari, Edge, etc.).

### Installation

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/yourusername/algorithmic-art-history-explorer.git
    cd algorithmic-art-history-explorer
    ```

    *(Note: Replace `yourusername` with the actual repository location.)*

2.  **Open the application:**

      * Locate the file named `index.html` in the root directory.
      * Right-click the file and select **Open with** $\rightarrow$ **[Your Web Browser]**.

The application will load directly in your browser, ready for use\!

## 💡 How to Use

1.  **Select a Base Style:** Choose a foundational art movement (e.g., *Impressionism*) from the dropdown menu.
2.  **Tune Parameters:** Use the generated sliders (e.g., *Brush Size*, *Color Variance*) to experiment with the style's core mechanics. Watch the canvas update instantly.
3.  **Blend Styles:** Select a second style (e.g., *Cubism*) in the "Blend with" dropdown.
4.  **Adjust Blend Factor:** Move the **Blend Factor** slider to see the generated artwork gradually morph from the base style to the blended style, observing the interpolated parameters.
5.  **Read Context:** Refer to the **Current Style Info** panel for historical context and an explanation of the underlying generative principles for the styles you are exploring.

## 🤝 Contributing

We welcome contributions to expand the Art Style library\! If you're interested in adding a new style (e.g., Futurism, Fauvism, Pop Art), please follow these steps:

1.  **Define the Algorithm:** Abstract the chosen art style into a set of core parameters and a dedicated JavaScript drawing function (similar to the examples in `artStyles`).
2.  **Fork the repository.**
3.  Create a new branch (`git checkout -b feature/AddPopArt`).
4.  Commit your changes and update the style selection dropdowns.
5.  Open a Pull Request with a clear description of the new style and its implemented parameters.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

-----

**Enjoy exploring the algorithms of art\!**