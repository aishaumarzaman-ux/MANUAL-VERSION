#  Assignment 3: Landing Page Conversion (Manual Version)

**Course:** MERN Stack + AI Engineering Bootcamp
**Version:** Version A (Manual HTML & CSS Implementation)

---

#  Project Overview

This project contains a manual implementation of a responsive clothing store landing page inspired by the **shopamp! Clothing Store** layout.

The website was developed using only **HTML5** and **CSS3** without JavaScript frameworks. The goal of the project is to demonstrate understanding of semantic HTML structure, responsive layouts, Flexbox positioning, reusable design components, and clean CSS styling techniques.

The page includes multiple sections commonly found in modern e-commerce websites, including:

* Navigation Bar
* Hero Section
* About Us
* Sale Banner
* Features Section
* Product Showcase
* Newsletter Subscription
* Latest News
* Collection Gallery
* Testimonials
* Location Section
* Footer

---


#  Technical Implementation

## 1. Semantic HTML Structure

The website is organized using semantic HTML5 elements to improve readability and structure.

### Main Elements Used

* `<header>` – Navigation area
* `<section>` – Content sections
* `<footer>` – Footer information
* `<button>` – Call-to-action controls
* `<ul>` and `<li>` – Navigation menus
* `<div>` – Layout containers

---

## 2. Flexbox Layout System

Flexbox was used throughout the project to create responsive layouts.

### Implemented Areas

### Navigation Bar

```css
display: flex;
justify-content: space-between;
align-items: center;
```

### Hero Section

A two-column layout was created using Flexbox to position content and image placeholders side by side.

### Cards and Products

Responsive card layouts were implemented using:

```css
display: flex;
flex-wrap: wrap;
gap: 25px;
```

This allows sections to adapt to smaller screen sizes.

---

## 3. Responsive Design

Media queries were added to improve mobile responsiveness.

### Mobile Features

* Stacked navigation menu
* Vertical content alignment
* Single-column gallery layout
* Flexible newsletter form
* Responsive footer structure

---

## 4. Design Components

The landing page contains reusable UI components:

* Product Cards
* Feature Cards
* News Cards
* Gallery Blocks
* Testimonial Section
* Newsletter Form

These components maintain visual consistency throughout the website.

---

#  Project Structure

```text
project-folder/
│
├── index.html
└── style.css
```

---

#  Learning Outcomes

Through this assignment, the following concepts were practiced:

* Semantic HTML5
* CSS3 Styling
* Flexbox Layouts
* Responsive Design
* Component-Based UI Structure
* Website Layout Planning
* Modern Landing Page Development

---

#  Technologies Used

* HTML5
* CSS3
* Visual Studio Code
* Live Server Extension

---

