# Glossary: 

kpointsfile: bandstruct.kpoints as created by bandstructKpoints JDFTx script

kticksfile: bandstruct.kpoints.in as supplied to bandstructKpoints JDFTx script

dosfile: totalE.dos or totalE.dosUp, totalE.dosDn. Requires dump DOS in the DFT input file

numpoints: Number of k points in a bandstructure calculation. Note that in spin polarized calculations, the total number of states (k points) is doubled
but in this package, the convention is that numpoints is the same as the spin unpolarized calculation. Functions that depend on spin (say spin polarized band structure) take an argument "spin" to correctly output data/plots.

numbands: Number of bands

dosfile_up, dosfile_dn: Spin polarized DFT outputted dos files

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

To access momentum matrix elements, use the following to write the necessary text files: 

write_momentum(filebase::AbstractString, kmesh::Vector{<:Integer}, momentum_file::AbstractString; 
    spin::Union{Val{'u'}, Val{'d'}, Val{'n'}})

We may then access these momentum matrix elements using: 

pwannier(pwannier_file::AbstractString, cell_map_file::AbstractString)

and 

momentum_matrix_elements(Hwannier::Array{Float64, 3}, cell_map::Array{Float64, 2}, Pwannier::Array{Float64, 4}, k::Vector{<:Real})

Note that all units in JJDFTX.jl are SI, therefore although the momentum matrix elements in jdftx are in Hartree atomic units, we must multiply by hbar/bohrtoangstrom.


# RPA Dielectric Functions and Density-Density Correlation Functions

The standard usage of this package calculates the imaginary value of the polarization at all frequencies and then performs a Kramers Kronig transformation to find the real value of the polarization. 

# Sampling the Fermi Surface

In calculations of intraband physical processes, such as spectral functions, one often requires a set of k points within a certain energy range of the Fermi energy, these may be found by using the function returnfermikpoints2d

# Heat capacities

Electronic and lattice heat capacities may be found through the functions in the heat_capacities.jl file

# Electron Self Energy 

The electron self energy may be calculated through the Migdal approximation. The function to do so is in the phonon_properties.jl file



