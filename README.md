# RADAR-RANGE-EQUATION

---

## Aim
To calculate the **maximum range of a radar system** using the **Radar Range Equation** and verify the results through **Scilab programming**.

---

## Theory
The **Radar Range Equation** is a key relationship used in radar system design to determine the maximum distance (**range**) at which a radar can detect a target.  

It is expressed as:

<img width="965" height="329" alt="image" src="https://github.com/user-attachments/assets/d8d311e3-5625-4a58-966c-ca75dbb5109d" />

---

## Algorithm

1. Initialize constants:
   - λ (wavelength) = 0.03 m  
   - σ (radar cross section) = 1 m²  

2. Vary each parameter while keeping the others constant:
   - **Pt:** 0.1 → 10  
   - **Gt:** 1 → 50  
   - **Pm:** 1e⁻¹⁵ → 1e⁻¹⁰  

3. Compute maximum range using:
   R_max = ((Pt * Gt² * λ² * σ) / ((4π)³ * Pm))¼


4. Plot the following:
   - `Pt vs Rmax` 
   - `Gt vs Rmax` 
   - `Pm vs Rmax`
     
---

## Procedure

1. **Refer to the Algorithm** and write the Scilab code for the experiment.  
2. **Open Scilab** on your system.  
3. **Create a New Editor File:**  
   - Go to `File → New → Script`.  
4. **Type Your Code** in the editor window.  
5. **Save the File** with a suitable name (e.g., `radar_range.sce`).  
6. **Execute the Code:**  
   - Press **F5** or click **Execute → File with echo**.  
7. **If Any Errors Occur:**  
   - Review and correct the code.  
   - Save and **run it again** until it executes successfully.

---

##  Code 
```scilab

Gr = 23;               
lm = 0.08;              
sigma = 50;             
pmin = 1e-12;          
Gt = 20;       
Pt = 1:10:5000;
Rmax1 = (((Pt .* Gt .* Gr .* (lm.^2) .* sigma) ./ (((4 * %pi).^3) .* pmin))).^(1/4);

subplot(3,1,1);
plot(Pt, Rmax1);


Pt = 255;           
Gt = 1:1:60;           
Rmax2 = (((Pt .* Gt .* Gr .* (lm.^2) .* sigma) ./ (((4 * %pi).^3) .* pmin))).^(1/4);

subplot(3,1,2);
plot(Gt, Rmax2);

Gt = 300;
pmin = logspace(-15, -9, 200);   
Rmax3 = (((Pt .* Gt .* Gr .* (lm.^2) .* sigma) ./ (((4 * %pi).^3) .* pmin))).^(1/4);

subplot(3,1,3);
plot(pmin, Rmax3);

```

## Output

<img width="1648" height="971" alt="image" src="https://github.com/user-attachments/assets/7a986a53-64d4-45d3-9b58-5fd283b745dd" />






## Manual Calculation

![WhatsApp Image 2025-11-25 at 21 48 30_361a9f7d](https://github.com/user-attachments/assets/97615202-c16a-4749-9523-a1eda1c885ef)




## Result

Thus, the maximum range of a radar system calculated using the Radar Range Equation is successfully verified using Scilab programming.

