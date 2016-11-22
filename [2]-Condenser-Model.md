## Calculate ho (Air Side , Heat Transfer Coefficient)

- Select Fin Equations (depend on Row Numbers and Fin Type ) 
 - Plain Fin > (Wang et al.2000c)
    - Case1 (N = 1)
    - Case2 (N >= 2)
 - Wavy Fin
    - Herringbone wavy fin >  (Beecher and Fagan.1987 > AMTD),(Webb.1990),(Kim et al.1997),(Wang et al.2002a)
    - Smooth Wavy Fin > (Mirth and Ramadhyani.1994)
 - Interrupt Fin 
    - Louver Fin - With Flat Tube > (Webb and Jung.1992),(Chang and Wang.1997),(Chang et al.2000)
    - Louver Fin - With Round Tube > (Chang et al.1995),(Chi et al.1998),(Wang et al.1999e)
    - Slit Fin > (Nakayama and Xu.1983),(Garimella et al.1997),(Du and Wang.2000)
    - Convex Louver Fin > (Hadata et al.1989),(Wang et al.1998a)

- Select XL (depend on Inline or Staggered tube arrangement)

## Input (Initial Conditions)

- Apply LMTD method to design the HX 
- Refrigerant Input State (Psat.cond , Tsup)
- Air Input State (The Air outlet of the evaporator , moist air ??)
- Geometry input (HX > Width, Height, Number of Rows, Fin thickness, Fin pitch, Transverse fin pitch, Longitudinal fin pitch, collar diameter, inner diameter , tube thickness...)

## Calculate State (Super heated, Saturation, Subcooled)

### For Single Phase (Superheated region ) -> Asup

- Qsup = mr * CprG (Trin - Ts)
- Qsup = UA*LMTD*F
   - F (depend on the flow type , parallel, counter ...), but usually F ~ 0.9 -> 1.0
   - LMTD (function of -> Trin , Ts , Tain , Taout)
     - Tain ,Trin and Ts you are already know. 
     - If you want to get Taout , follow the concept here , Qsup = ma*Cpa(Taout-Tain) , ma = rhoa * Vfr * Afr
   - UA  = f(noho,hi,Asup, Asup.i (Asat / (Ao/Ai)))
     - noho (previously calculate from air side)
     - hi (Visc.avg , k.avg , Pr.avg > G > ReG > f > Nu > hi)
- If Asup < Atotal, goto Saturated Region , else condenser end up in super heated region , we have to iterate by guessing Tsat.out to get the exit state of condenser in super heated region. 

### For Two Phase (Saturated region) -> Asat

- We apply(Shah.1979 Two phase heat transfer coefficient model) -> hL , hcm
- First , we assume the quality is equal to 0
- Qsat = mr * isLG * (1-x) = UA * LMTD *F (F = 0.9 usually) 
  - for LMTD = f(Ts , Tain , Taout) -> Taout
  - UA = f(noho, Asat, Asat.i, hcm) -> Asat
  - If Asat > (Atotal - Asup) goto Subcooled , otherwise , iterate quality to get the exit state of condenser in saturation region

### For Single Phase (Subcooled region) -> Get Tsub.out

- similar concept to Super heated region