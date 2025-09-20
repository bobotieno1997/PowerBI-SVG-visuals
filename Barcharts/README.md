# 📊 Power BI SVG Visuals – DAX Formulas  

This file contains **ready-to-use DAX measures** for building custom SVG-based visuals in Power BI.  
Simply copy and paste the measure you need into your Power BI model and use it in a **Table/Matrix visual as an Image URL**.  

---

## 🎨 Gradient Bar Chart  

This measure creates a bar chart with a **smooth left-to-right color gradient**.  

```DAX
Gradient Bar Chart =
VAR Bar_Fill = ([Total Customers] / [All Customers]) * 900
VAR Bar_Text = ([Total Customers] / [All Customers])
VAR Formatted_Bar_Text = FORMAT(Bar_Text, "#.0%")
VAR SVG_Data_URL = "data:image/svg+xml;utf8,"
VAR SVG_Start = "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 500 25'>"
VAR SVG_Data =
"<defs>
    <linearGradient id='gradient' x1='0%' y1='0%' x2='100%' y2='0%'>
        <stop offset='0%' style='stop-color: #3A2761' />
        <stop offset='100%' style='stop-color: #f9c449' />
    </linearGradient>
</defs>
<rect fill='url(#gradient)' x='10' y='5' rx='5' ry='5' width='" & Bar_Fill & "' height='20' />
<text font-family='Segoe UI Light' font-size='20' font-weight='bold' fill='grey' x='" & Bar_Fill + 20 & "' y='20'>" & Formatted_Bar_Text & "</text>"
VAR SVG_End = "</svg>"
RETURN
SVG_Data_URL & SVG_Start & SVG_Data & SVG_End
```

---

## 📊 Rounded Bar Chart  

This measure creates a **solid-colored bar chart with rounded corners**.  

```DAX
Per of Total Customers =
VAR Bar_Fill = ([Total Customers] / [All Customers]) * 900
VAR Bar_Text = ([Total Customers] / [All Customers])
VAR Formatted_Bar_Text = FORMAT(Bar_Text, "#.0%")
VAR SVG_Data_URL = "data:image/svg+xml;utf8,"
VAR SVG_Start = "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 500 50'>"
VAR SVG_Data =
"<rect fill='#3A2761' x='10' y='10' rx='10' ry='10' width='" & Bar_Fill & "' height='30' />
<text font-family='Segoe UI Light' font-size='25' font-weight='bold' fill='grey' x='" & Bar_Fill + 25 & "' y='32'>" & Formatted_Bar_Text & "</text>"
VAR SVG_End = "</svg>"
RETURN
SVG_Data_URL & SVG_Start & SVG_Data & SVG_End
```

---

## 🛠️ How to Use
1. Copy the measure code above into your Power BI model.  
2. Replace `[Total Customers]` and `[All Customers]` with your own measures or fields.  
3. Place the measure in a Table/Matrix visual and format it as **Image URL**.  
4. Slice/filter your report — the bars update dynamically.  

---

## 📌 Notes
- **ViewBox Width:** Both measures use a width of `500` — adjust if you need longer or shorter bars.  
- **Colors:**  
  - Gradient uses a purple-to-gold color blend.  
  - Rounded bar uses a single solid color `#3A2761`.  
- **Font:** Uses *Segoe UI Light* (Power BI default), but you can switch to any web-safe font.  

---

## 🤝 Contribute  
If you create new SVG visuals, feel free to add them to this file and open a PR — let’s expand the library together!  

---

## 📜 License  
This file is open-source under the **MIT License** — free to use, adapt, and share.  

