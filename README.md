# my-gallery
📸 Photo Gallery Website

A simple and responsive Photo Gallery built using HTML5 and CSS3.
This project demonstrates how to create a modern grid-based layout using CSS Grid with hover effects and image captions.

🌟 Features

📱 Responsive grid layout (auto-adjusts to screen size)

🖼️ Image cards with captions

✨ Smooth hover zoom effect

🎨 Clean and minimal UI design

📦 Lightweight (No external libraries required)

🛠️ Technologies Used

HTML5 – Page structure

CSS3 – Styling and layout

CSS Grid

Flexbox (centering elements)

Hover animations

Box shadows

📂 Project Structure
photo-gallery/
│
├── index.html   # Main HTML file (includes CSS styling)
└── README.md    # Project documentation
🚀 How to Run the Project

Copy the code into a file named index.html

Save the file.

Open it in any modern browser:

Google Chrome

Mozilla Firefox

Microsoft Edge

Safari

No installation or dependencies required.

🧠 How It Works

The gallery uses CSS Grid with:

grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));

This automatically:

Adjusts the number of columns based on screen size

Ensures each item is at least 250px wide

Creates a fully responsive layout

Each .gallery-item:

Has a box shadow

Uses border-radius

Scales slightly on hover using transform: scale(1.03)

Images use:

object-fit: cover;

This ensures images fill the container without distortion.

📷 Image Source

Images are loaded dynamically from:

Picsum Photos
https://picsum.photos/

This service provides free placeholder images for testing and demo projects.

📈 Possible Improvements

Add lightbox effect on image click 🔍

Add image filtering (Nature, Animals, etc.)

Add lazy loading for performance

Add animation on page load

Convert into a dynamic gallery using JavaScript

Add dark mode toggle 🌙

Fetch images from an API

🎯 Learning Objectives

This project helps you practice:

CSS Grid layout

Responsive design principles

Hover animations

Card-style UI design

Clean HTML structure

📄 License

This project is free to use for educational and personal purposes.
output:
  https://logapriyatharani069-commits.github.io/my-gallery/
