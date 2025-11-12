# 🧬 Metabolic Pathway Visualizer

> An interactive, visual web application for students and researchers to explore the complex network of human metabolic pathways.

This single-page web application provides a user-friendly interface to browse, search, and visualize detailed metabolic pathway diagrams from the KEGG database.

![App Screenshot](httpsax://placeholder.com/1200x600/f3f4f6/3b82f6?text=App+Screenshot+Placeholder)
*(Replace this with a screenshot of your running application)*

## 🚀 Features

* **👋 Welcome Screen:** A user-friendly starting point.
* **🧭 Dual-Mode Sidebar:**
    * 📚 **Browse Mode**: Explore a categorized list of ~120 human pathways, enhanced with icons and colors for easy navigation.
    * 🔎 **Filter Pathways**: Instantly filter the browse list by name as you type.
    * 🌎 **Global Search**: Search the *entire* KEGG database for any compound, gene, or enzyme (like "ATP" or "Pyruvate") and see all human pathways it's involved in.
* **🎨 Interactive Diagram Viewer:**
    * View high-resolution, official pathway maps from the KEGG database.
    * 🔍 **Zoom Controls**: Zoom in, zoom out, and reset the view.
    * **Pan Controls**: Pan across large diagrams by scrolling (horizontally and vertically).
* **📱 Responsive Design:** The layout works smoothly on both desktop and mobile devices.

## 🛠️ Technologies Used

* **HTML5**
* **Tailwind CSS** (via CDN)
* **Vanilla JavaScript (ES6+)**

## 🌐 API & Data

This application is powered entirely by the public **KEGG (Kyoto Encyclopedia of Genes and Genomes) REST API**.

* **Pathway Diagrams:** Fetched directly from `rest.kegg.jp`.
* **Global Search:** Uses the KEGG `find` operation. To bypass browser cross-origin security (CORS) restrictions, this feature uses the `api.allorigins.win` public proxy to fetch data.

## Quick Start

## Demo

https://swapnilgopale.github.io/Metabolic-Pathway-Visualizer/

No installation is required. This is a single-file application.

1.  Download the `metabolic_pathways.html` file.
2.  Open it in any modern web browser (like Chrome, Firefox, or Safari).
3.  An **internet connection is required** to fetch data from the KEGG API.
