All WinAct input files contain description of the body compartments with corresponding transfers and compartments description.  
An example of input file:
```
WinActInputFile for Tc-99m 
Creation time 10.01.2023 14:00
THALF 25.000E-002
COMPARTMENTS  A(0)                     <- Delimiter for initial condition block
bone-surf  0.000E+000
blood      0.000E+000
lung       0.000E+000
END LIST                               <- Delimiter for end of block
TRANSFERS                 (/d)         <- Delimiter for start of transfer data
lung       ->blood      1.6400E-011
kidneys    ->UB         1.0000E-005
EOF Data
```
## Rows description
The first two lines are comments. It have additional information about files and are ignored during file reading.   
`THALF` row contains half-live time for radionuclide under study. Half-live expressed in **days**.  
`COMPARTMENTS` row contains initial activity (in **Becquerels**) for indicated compartments. This fiels can be empty.  
`END LIST` is the indicator of compartments list end.  
`TRANSFERS` is the list of transfers of radionuclide between compartments. The list contains both 'start' and 'end' compartment and transfer time. The transfer time expressed in **days**. Compartments delimeter is `->`.  
`EOF Data` is the end of list marker.

## Input rules
WinAct programm has limit for all compartments name length. It's 10 symbols. It's not also allowed to use whitespaces for compartment name. For example, allowed names are following: `bone-surf`, `red-marrow`, `bone_surf`, `lung_1`, `lung-2`, ... . Incorrect names are `bone surf`(white space), `bone-surface`(exceeds size limit), `lung 1` (white space), et al.  
For transfers like `lung->blood->kidneys->...` use equal name for intermediate compartment. For example, transfers `lung->blood`, `blood-kidneys` will have equal name of `blood` compartment, because it's middle compartment.