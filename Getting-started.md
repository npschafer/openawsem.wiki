# Install Python using Anaconda

Download anaconda with python3.x from this page https://www.anaconda.com/download/

# Create an OpenMMAWSEM Anaconda environment

conda create -n OpenMMAWSEM

source activate OpenMMAWSEM

It is possible to list, create or remove the environments using conda-env

# Install OpenMM using Anaconda

conda install -c omnia openmm pdbfixer mdtraj

conda install -c anaconda biopython

# Get the OpenMMAWSEM code from the Github repository

git clone https://github.com/npschafer/openmmawsem.git

# Run an example

On the examples/1r69 folder:

python -i ../../openmmawsem.py 

res_names=prepare_pdb('1r69.pdb','A')

S=OpenMMAWSEMSystem('1r69-openmmawsem.pdb',res_names)

apply_con_term(S)

apply_chain_term(S)

apply_chi_term(S)

apply_excl_term(S)

apply_rama_term(S)

apply_direct_term(S)

apply_mediated_term(S)

apply_contact_term(S)

apply_beta_term(S)

apply_pap_term(S)

apply_dsb_term(S)

apply_helix_term(S)

apply_associative_memory_term(S)

...and run in openmm