# Carbon Emission Calculator

A simple web-based calculator for estimating carbon dioxide emissions from fuel and energy consumption.

This project is designed as a fast, lightweight, and GitHub-friendly mini project. It runs directly in the browser with no backend and no framework.

## Features

- Calculate CO₂ emissions from multiple activity sources
- Editable activity data and emission factors
- Built-in default sources:
  - Natural Gas
  - Coal
  - Diesel
  - Gasoline
  - LPG
  - Electricity
  - Custom source
- Total emissions in kgCO₂ and tCO₂
- Contribution breakdown by source
- CSV export
- LocalStorage autosave
- Responsive dark-green UI
- GitHub Pages ready

## Formula

```txt
Emissions = Activity Data × Emission Factor
```

The result is calculated in kgCO₂. The app also converts the total result into tCO₂.

## Project Structure

```txt
carbon-emission-calculator/
│
├── index.html
├── README.md
├── LICENSE
└── .gitignore
```

## How to Run Locally

Clone this repository:

```bash
git clone https://github.com/yourusername/carbon-emission-calculator.git
cd carbon-emission-calculator
```

Open the app:

```bash
start index.html
```

For macOS:

```bash
open index.html
```

For Linux:

```bash
xdg-open index.html
```

You can also simply double-click `index.html`.

## Deployment with GitHub Pages

1. Push this project to GitHub.
2. Open your repository.
3. Go to **Settings**.
4. Open **Pages**.
5. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Save.
7. Your calculator will be available as a public website.

## Default Emission Factors

The app includes editable default factors for quick educational calculations.  
These values should be checked and adjusted based on your preferred standard, region, or course reference before official use.

## Disclaimer

This calculator is intended for educational and preliminary estimation purposes only.  
Do not use it for official carbon accounting, regulatory reporting, or financial carbon market decisions without validation.

## Future Improvements

- Add CO₂e support for CH₄ and N₂O
- Add Scope 1, Scope 2, and Scope 3 classification
- Add chart export as PNG
- Add yearly/monthly reporting mode
- Add custom emission factor library
- Add PDF report export

## Author

Muhammad Reyvan Andrian  
Petroleum Engineering Student  
Institut Teknologi Bandung

## License

This project is licensed under the MIT License.
