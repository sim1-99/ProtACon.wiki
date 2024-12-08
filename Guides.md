# Output overview

The output you get from a ProtACon run changes depending on the command executed: `on_chain` or `on_set`. Let's start.

## `on_chain` output

Being 1HPV the PDB code of an example protein, the following files are saved during the run.

### Files

- **1HPV_residue_df.csv**

  > The data frame containing the information about the amino acids that constitute the peptide chain.

### Plots

- **1HPV_distance_and_contact.png**

  > The distance and the normalized contact maps between each couple of amino acids.

  ![1HPV_distance_and_contact](https://github.com/user-attachments/assets/2b89e87d-b1c0-4054-a140-b98dd8e291c8)

- **1HPV_binary_contact_map.png**

  > The binary thresholded contact map between each couple of amino acids.

  ![1HPV_binary_contact_map](https://github.com/user-attachments/assets/830ded3c-abdd-4c15-acd2-59a8fc365598)

- **1HPV_att_layer_30.png**

  > The attention matrices from each head of the last layer (whose head n.14 is the one that specializes in detecting contacts between residues).

  ![1HPV_att_layer_30](https://github.com/user-attachments/assets/f6b28dff-e476-4502-a93e-62fca8261a1c)

- **1HPV_att_layer_avg.png**

  > The averages of the attention matrices independently computed for each layer.

  ![1HPV_att_layer_avg](https://github.com/user-attachments/assets/0c242e4c-aa05-46cc-a696-03334269fc44)

- **1HPV_att_model_avg.png**

  > The average of the layer attention averages, relative to the whole model.

  ![1HPV_att_model_avg](https://github.com/user-attachments/assets/e33185b0-03bf-407d-865b-33beca162449)

- **1HPV_att_to_aa.png**

  > The heatmaps of the total attention given to each amino acid.

  ![1HPV_att_to_aa](https://github.com/user-attachments/assets/a2e3d9ab-e727-45f1-b224-8df2479e0c5d)

- **1HPV_att_sim.png**

  > The heatmap of the attention similarity between each couple of amino acids.

  ![1HPV_att_sim](https://github.com/user-attachments/assets/c9b3e1b1-cd37-43f6-9e6e-bcbe9c8b60d0)

- **1HPV_att_align_heads.png**

  > The heatmap of the attention alignment of each head.

  ![1HPV_att_align_heads](https://github.com/user-attachments/assets/994e5316-2cc0-4d67-b9c3-59eb80514d08)

- **1HPV_att_align_layers.png**

  > The bar plot of the attention alignment of each layer.

  ![1HPV_att_align_layers](https://github.com/user-attachments/assets/07829940-ea9b-43cb-af27-e32067896bcb)