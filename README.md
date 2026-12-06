# Responsive Web Design – Desktop to Mobile View

## 📌 Project Description
This project demonstrates how to create a responsive web page that automatically adjusts its layout from desktop screens to mobile screens without horizontal overflow.

The desktop view displays the image and registration form side by side. When the screen size becomes smaller, the layout changes into a single column.

## 🛠️ Technologies Used
- HTML
- CSS
- CSS Media Queries
- Responsive Web Design

## 📖 Concepts Covered

### 1. CSS Box Sizing
- `box-sizing: border-box`
- Proper width calculation
- Preventing unwanted overflow

### 2. Responsive Images
- `max-width: 100%`
- `height: auto`

### 3. Media Queries
- Using `@media (max-width: 768px)`
- Changing two-column layout into one-column layout
- Adjusting layout for smaller screens

### 4. Responsive Form
- Making form inputs flexible
- Avoiding fixed widths
- Adjusting form elements for mobile screens

## 💻 CSS Example

```css
* {
    box-sizing: border-box;
}

.container {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
}

.container > div {
    min-width: 0;
}

img {
    max-width: 100%;
    height: auto;
}

input {
    width: 100%;
}

@media (max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

## 🎯 Project Objectives
- Create a responsive webpage.
- Prevent horizontal scrolling.
- Avoid content overflow on mobile screens.
- Make images and form elements responsive.
- Maintain a clean layout on different screen
