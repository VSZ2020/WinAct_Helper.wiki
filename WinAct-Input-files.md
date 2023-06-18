All WinAct input files contains description of the body compartments with corresponding transfers and compartments description.  
An example of input file:
```
WinActInputFile
Creation time 10.01.2023 14:00
THALF 0.0000E+000
COMPARTMENTS  A(0)                     <- Delimiter for initial condition block
Bone-surf  0.000E+000
Blood      0.000E+000
Lung       0.000E+000
END LIST                               <- Delimiter for end of block
TRANSFERS                 (/d)         <- Delimiter for start of transfer data
Lung       ->Blood      1.6400E-011
Kidneys    ->UB         1.0000E-005
EOF Data
```
`THALF` row contains half-live time for radionuclide under study. Half-live expressed in **days**.
`COMPARTMENTS` contains initial activity (in **Becquerels**) for indicated compartments. This fiels can be empty.
`END LIST` is the indicator of compartments list end.
`TRANSFERS` is the list if transfers of radionuclide between compartments. The list contains both 'start' and 'end' compartment and transfer time. The transfer time expressed in **days**. Compartments delimeter is `->`.
`EOF Data` is the end of list marker.