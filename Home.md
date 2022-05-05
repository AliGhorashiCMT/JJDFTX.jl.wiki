# Glossary: 

kpointsfile: bandstruct.kpoints as created by bandstructKpoints JDFTx script

kticksfile: bandstruct.kpoints.in as supplied to bandstructKpoints JDFTx script

dosfile: totalE.dos or totalE.dosUp, totalE.dosDn. Requires dump DOS in the 

# Important Methods: 

density_of_states(dosfile::AbstractString; return_tot=false)
density_of_states(dosfile_1::AbstractString, dosfile_2::AbstractString)

Plots the DOS- either spin polarized or not



