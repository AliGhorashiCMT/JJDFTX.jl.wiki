# Glossary: 

kpointsfile: bandstruct.kpoints as created by bandstructKpoints JDFTx script

kticksfile: bandstruct.kpoints.in as supplied to bandstructKpoints JDFTx script

dosfile: totalE.dos or totalE.dosUp, totalE.dosDn. Requires dump DOS in the 

# Important Methods: 

density_of_states(dosfile::AbstractString; return_tot=false)
density_of_states(dosfile_1::AbstractString, dosfile_2::AbstractString)

Plots the DOS- either spin polarized or not

bandstructkpoints2q() Loads the kpoints in the bandstruct.kpoints file- this may be used for convenience when plotting phonon/plasmon dispersions along the same path as an electronic structure calculation


dos_properties(dosfile::AbstractString) Tells the user where the DOS vanishes- which can be used to tell where the bandgaps lie

# General Procedure

The majority of methods are catered to calculations of physical properties based on MLWFs. The procedure to do this is outlined below: 

First use: 
write_map_write_h(filebase::AbstractString, kmesh::Vector{<:Real}; spin::Union{Val{'u'}, Val{'d'}, Val{'n'}}=Val('n'))

To write two text files containing the wannier hamiltonian and cellmap. These are then read in by the function 

hwannier(filebase::AbstractString, nbands::Integer)

Note that in this function we use the Julia reshape method, so we must permute the second and third dimensions. This is because Julia uses Fortran ordering of arrays whereas Python uses C ordering. 