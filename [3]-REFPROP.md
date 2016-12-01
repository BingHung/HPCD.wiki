REFPROP , a software (database) from NIST , that you can look up for thermal properties。



'An environment variable can be set to specify the locations of the fluid files.  This can
'be done under Start/Settings/Control Panel/System/Advanced/Environment Variables.  A new
'variable called RPPrefix should be created with a value of "C:\Program Files\Refprop" (or
'the directory where Refprop is located).  The Refprop FAQ page shows pictures of these variables.

'Alternatively:
'Change the following to the location of the fluid files and of the mixture files (those with .MIX).
'If the file Refprop.DLL is not located in the application workspace, then see note below.
'DO NOT IMPLEMENT BOTH OF THESE METHODS, change either the paths below or modify the environment variables, not both.

    Private Const FluidsDirectory As String = "fluids\"
    Private Const MixturesDirectory As String = "mixtures\"

    '----Usually the files are located here, so comment out the two lines above and use these two:
    'Private Const FluidsDirectory As String = "c:\ProgramFiles\REFPROP\fluids\"
    'Private Const MixturesDirectory As String = "c:\ProgramFiles\REFPROP\mixtures\"

    'REFPROP Excel Functions (See the file "REFPROP with Instructions and Help.XLS" for more details.)
    'Arguments:  (FluidName, InpCode, Units, Prop1, Prop2)
    'FluidName = text,  fluid must be either in Fluids or Mixtures sub directories.
    'InpCode   = name and order of Prop1 and Prop2.
    '            "TP" would mean Prop1 is Temperature, Prop2 is Pressure (need quotes)
    '            Valid InpCodes:  TP,TD,TH,TS,TE,TQ,PD,PH,PS,PE,PQ,DH,DS,DE,HS
    '            To define saturated liquid or vapor inputs:  TLIQ, TVAP, PLIQ, PVAP
    '            Other:  Crit, Trip, TMelt, PMelt, TSubl, PSubl
    '
    '            The word "Optional" appears in the argument listings below to indicate that
    '            PROP2 is not always required depending on the InpCode argument.
    '            In some cases, PROP1 is also optional.
    '
    'Units     = "SI", "SI with C" (or just "C"), "Molar SI", "E", "molar E", "cgs", "mks", "M" (need quotes).  "SI" is used by default if no input is given. (Unless DefaultUnits changed in VBA code)
    'Prop1     = numerical value of the first input property (in the units of the previous line)
    'Prop2     = numerical value of the second input property (if required).

    'Function Temperature           (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Pressure              (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Density               (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function CompressibilityFactor (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function LiquidDensity         (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function VaporDensity          (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Volume                (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Energy                (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Enthalpy              (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Entropy               (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function IsochoricHeatCapacity (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Cv                    (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function IsobaricHeatCapacity  (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Cp                    (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Csat                  (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function SpeedOfSound          (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Sound                 (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Quality               (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function LatentHeat            (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function HeatOfVaporization    (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function HeatOfCombustion      (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function GrossHeatingValue     (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function NetHeatingValue       (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function JouleThomson          (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function IsentropicExpansionCoef       (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function IsothermalCompressibility     (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function VolumeExpansivity             (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function AdiabaticCompressibility      (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function AdiabaticBulkModulus          (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function IsothermalExpansionCoef       (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function IsothermalBulkModulus         (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function SecondVirial          (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Viscosity             (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function ThermalConductivity   (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function Prandtl               (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function SurfaceTension        (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function DielectricConstant    (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function MolarMass             (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function EOSMax                (FluidName, InpCode, Units, Prop1, Optional Prop2)
    'Function EOSMin                (FluidName, InpCode, Units, Prop1, Optional Prop2)